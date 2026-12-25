# CS:APP Bomb Lab — รายงานการปลดชนวน

**รายวิชา:** 204437 ความปลอดภัยระบบคอมพิวเตอร์
**ผู้จัดทำ:** ภูมิธาดา ธุวานนท์ (6710504255)
**ไฟล์ที่วิเคราะห์:** `bomb` (ELF 64-bit LSB executable, x86-64, not stripped)

## สรุปผล

| Phase | รหัสที่ใช้ปลดชนวน | ชนิดข้อมูลนำเข้า |
|---|---|---|
| 1 | `Border relations with Canada have never been better.` | สตริง |
| 2 | `1 2 4 8 16 32` | ตัวเลข 6 ตัว |
| 3 | `0 207` | ตัวเลข 2 ตัว (switch / jump table) |
| 4 | `7 0` | ตัวเลข 2 ตัว (ฟังก์ชัน recursive) |
| 5 | `ionefg` | สตริง 6 ตัวอักษร |
| 6 | `4 3 2 1 6 5` | ตัวเลข 6 ตัว (linked list) |
| Secret | `22` (และต่อท้าย Phase 4 ด้วย `DrEvil`) | ตัวเลข 1 ตัว (binary search tree) |

ไฟล์ `solution.txt` ใน repository นี้เก็บรหัสทั้งหมดไว้ ทดสอบได้ด้วยคำสั่ง

```bash
./bomb solution.txt
```

ผลการทดสอบ:

```
Welcome to my fiendish little bomb. You have 6 phases with
which to blow yourself up. Have a nice day!
Phase 1 defused. How about the next one?
That's number 2.  Keep going!
Halfway there!
So you got that one.  Try this one.
Good work!  On to the next...
Curses, you've found the secret phase!
But finding it and solving it are quite different...
Wow! You've defused the secret stage!
Congratulations! You've defused the bomb!
```

## การเตรียมสภาพแวดล้อม

```bash
uname -m          # x86_64
chmod +x bomb
file bomb         # ELF 64-bit LSB executable, x86-64, ... not stripped
```

ไฟล์นี้ **not stripped** จึงยังมีชื่อฟังก์ชันเหลืออยู่ เช่น `phase_1`, `explode_bomb`, `secret_phase` ทำให้วาง breakpoint ด้วยชื่อฟังก์ชันได้

ก่อนเริ่มทุก phase ผมวาง breakpoint ที่ `explode_bomb` เป็นตาข่ายกันพลาด ถ้าป้อนผิด GDB จะหยุดก่อนที่ระเบิดจะทำงาน แล้วสั่ง `kill` เพื่อเริ่มใหม่ได้

```
(gdb) break explode_bomb
```

เพื่อจะได้ไม่ต้องพิมพ์รหัสซ้ำ ผมเพิ่มรหัสของ phase ที่ผ่านแล้วลงในไฟล์ทีละบรรทัด แล้วรันด้วย `run solution.txt` (โปรแกรมอ่านจากไฟล์จนหมด แล้วจึงสลับไปรับจาก stdin ตามที่ `bomb.c` อธิบายไว้)

ข้อตกลงการเรียกฟังก์ชันของ x86-64 ที่ใช้ตลอดการวิเคราะห์: อาร์กิวเมนต์ตัวที่ 1–6 ส่งผ่าน `%rdi, %rsi, %rdx, %rcx, %r8, %r9` ตามลำดับ และค่าที่คืนกลับอยู่ใน `%rax`

---

## Phase 1 — เปรียบเทียบสตริง

### Assembly

```
(gdb) disassemble phase_1
  400ee0:  sub    $0x8,%rsp
  400ee4:  mov    $0x402400,%esi
  400ee9:  call   401338 <strings_not_equal>
  400eee:  test   %eax,%eax
  400ef0:  je     400ef7 <phase_1+0x17>
  400ef2:  call   40143a <explode_bomb>
  400ef7:  add    $0x8,%rsp
  400efb:  ret
```

### แนวคิด

- `%rdi` คือสตริงที่ผู้ใช้ป้อน (ส่งมาจาก `main`) ส่วน `%esi` ถูกตั้งเป็นค่าคงที่ `0x402400`
- จากนั้นเรียก `strings_not_equal(input, 0x402400)` ถ้าคืนค่า 0 (สตริงเท่ากัน) `je` จะกระโดดข้าม `explode_bomb`
- **เงื่อนไขที่ต้องทำให้เป็นจริง:** สตริงที่ป้อนต้องตรงกับสตริงที่เก็บไว้ที่ address `0x402400` ทุกตัวอักษร

### คำสั่ง GDB

```
(gdb) x/s 0x402400
0x402400:  "Border relations with Canada have never been better."
```

`x/s` อ่านหน่วยความจำที่ address นั้นแล้วแสดงผลเป็นสตริง C (อ่านไปจนเจอ `\0`)

### คำตอบ

```
Border relations with Canada have never been better.
```

**เหตุผลที่ผ่าน:** `strings_not_equal` คืนค่า 0 ทำให้ `je` กระโดดข้ามการเรียก `explode_bomb`

---

## Phase 2 — ลำดับเรขาคณิต (loop)

### Assembly

```
(gdb) disassemble phase_2
  400f02:  mov    %rsp,%rsi
  400f05:  call   40145c <read_six_numbers>
  400f0a:  cmpl   $0x1,(%rsp)              ; a[0] == 1 ?
  400f0e:  je     400f30
  400f10:  call   40143a <explode_bomb>
  ...
  400f17:  mov    -0x4(%rbx),%eax          ; eax = a[i-1]
  400f1a:  add    %eax,%eax                ; eax = 2 * a[i-1]
  400f1c:  cmp    %eax,(%rbx)              ; a[i] == 2*a[i-1] ?
  400f1e:  je     400f25
  400f20:  call   40143a <explode_bomb>
  400f25:  add    $0x4,%rbx                ; i++
  400f29:  cmp    %rbp,%rbx
  400f2c:  jne    400f17
  ...
  400f30:  lea    0x4(%rsp),%rbx           ; rbx = &a[1]
  400f35:  lea    0x18(%rsp),%rbp          ; rbp = &a[6] (จุดสิ้นสุด)
  400f3a:  jmp    400f17
```

### แนวคิด

1. `read_six_numbers` ใช้ `sscanf` กับรูปแบบ `"%d %d %d %d %d %d"` (ดูได้จาก `x/s 0x4025c3`) แล้วเก็บตัวเลขลง array `a[0..5]` ที่ตำแหน่ง `%rsp` ถ้าอ่านได้น้อยกว่า 6 ตัว ระเบิดจะทำงาน
2. `cmpl $0x1,(%rsp)` บังคับให้ **a[0] = 1**
3. loop ใช้ `%rbx` เป็น pointer ไล่จาก `&a[1]` ไปถึงก่อน `&a[6]` โดยมีระยะห่าง 4 byte ต่อสมาชิก เพราะเป็น `int`
4. ในแต่ละรอบตรวจว่า **a[i] = 2 × a[i−1]**

แปลงเป็น C ได้ดังนี้

```c
if (a[0] != 1) explode_bomb();
for (int i = 1; i < 6; i++)
    if (a[i] != 2 * a[i-1]) explode_bomb();
```

### คำสั่ง GDB

```
(gdb) x/s 0x4025c3
0x4025c3:  "%d %d %d %d %d %d"
(gdb) break *0x400f0a          # หยุดหลัง read_six_numbers
(gdb) run solution.txt
(gdb) x/6dw $rsp
0x7fffffff9a70:  1   2   4   8
0x7fffffff9a80:  16  32
```

`x/6dw $rsp` แสดง word ขนาด 4 byte จำนวน 6 ตัวในรูปเลขฐานสิบ ใช้ยืนยันว่าตัวเลขที่ป้อนถูกเก็บไว้บน stack ตามลำดับจริง

### คำตอบ

```
1 2 4 8 16 32
```

**เหตุผลที่ผ่าน:** ตัวแรกเป็น 1 และแต่ละตัวมีค่าเป็นสองเท่าของตัวก่อนหน้า

---

## Phase 3 — switch statement (jump table)

### Assembly

```
(gdb) disassemble phase_3
  400f47:  lea    0xc(%rsp),%rcx          ; &y
  400f4c:  lea    0x8(%rsp),%rdx          ; &x
  400f51:  mov    $0x4025cf,%esi          ; "%d %d"
  400f5b:  call   sscanf
  400f60:  cmp    $0x1,%eax               ; อ่านได้ > 1 ตัว
  400f63:  jg     400f6a
  400f65:  call   explode_bomb
  400f6a:  cmpl   $0x7,0x8(%rsp)          ; x > 7 (unsigned) -> ระเบิด
  400f6f:  ja     400fad
  400f71:  mov    0x8(%rsp),%eax
  400f75:  jmp    *0x402470(,%rax,8)      ; goto table[x]
  400f7c:  mov    $0xcf,%eax              ; case 0: 207
  ...
  400fbe:  cmp    0xc(%rsp),%eax          ; y == eax ?
  400fc2:  je     400fc9
  400fc4:  call   explode_bomb
```

### แนวคิด

1. อ่านตัวเลข 2 ตัวคือ `x` และ `y`
2. `ja` เป็นการเปรียบเทียบแบบ **unsigned** จึงบังคับให้ 0 ≤ x ≤ 7 (ค่าลบจะกลายเป็นเลข unsigned ที่ใหญ่มาก และไปตกที่ `explode_bomb`)
3. `jmp *0x402470(,%rax,8)` เป็นรูปแบบของ **jump table** ซึ่งคอมไพเลอร์สร้างจาก `switch` โดยแต่ละช่องในตารางเก็บ address ขนาด 8 byte
4. แต่ละ case ตั้งค่า `%eax` เป็นค่าคงที่ แล้วตรวจว่า `y` ต้องเท่ากับค่านั้น

### คำสั่ง GDB

```
(gdb) x/s 0x4025cf
0x4025cf:  "%d %d"
(gdb) x/8gx 0x402470
0x402470:  0x0000000000400f7c  0x0000000000400fb9
0x402480:  0x0000000000400f83  0x0000000000400f8a
0x402490:  0x0000000000400f91  0x0000000000400f98
0x4024a0:  0x0000000000400f9f  0x0000000000400fa6
```

`x/8gx` แสดง giant word ขนาด 8 byte จำนวน 8 ตัวเป็นเลขฐานสิบหก ซึ่งก็คือ address ปลายทางของ case 0–7 นำ address แต่ละตัวไปจับคู่กับคำสั่ง `mov` ใน disassembly จะได้ตารางคำตอบดังนี้

| x | ปลายทาง | ค่าที่ y ต้องเป็น |
|---|---|---|
| 0 | 0x400f7c | 0xcf = **207** |
| 1 | 0x400fb9 | 0x137 = 311 |
| 2 | 0x400f83 | 0x2c3 = 707 |
| 3 | 0x400f8a | 0x100 = 256 |
| 4 | 0x400f91 | 0x185 = 389 |
| 5 | 0x400f98 | 0xce = 206 |
| 6 | 0x400f9f | 0x2aa = 682 |
| 7 | 0x400fa6 | 0x147 = 327 |

### คำตอบ

```
0 207
```

(คู่อื่นในตารางก็ผ่านได้ทั้งหมด เช่น `1 311`)

**เหตุผลที่ผ่าน:** x = 0 ทำให้กระโดดไปที่ 0x400f7c ซึ่งตั้ง eax = 207 และ y = 207 ตรงกัน

---

## Phase 4 — ฟังก์ชัน recursive (binary search)

### Assembly

```
(gdb) disassemble phase_4
  40101a:  mov    $0x4025cf,%esi          ; "%d %d"
  401024:  call   sscanf
  401029:  cmp    $0x2,%eax               ; ต้องอ่านได้ 2 ตัวพอดี
  40102c:  jne    401035
  40102e:  cmpl   $0xe,0x8(%rsp)          ; x <= 14 (unsigned)
  401033:  jbe    40103a
  401035:  call   explode_bomb
  40103a:  mov    $0xe,%edx               ; func4(x, 0, 14)
  40103f:  mov    $0x0,%esi
  401044:  mov    0x8(%rsp),%edi
  401048:  call   func4
  40104d:  test   %eax,%eax               ; ต้องคืน 0
  40104f:  jne    401058
  401051:  cmpl   $0x0,0xc(%rsp)          ; y == 0
  401056:  je     40105d
  401058:  call   explode_bomb
```

```
(gdb) disassemble func4
  400fd2:  mov    %edx,%eax
  400fd4:  sub    %esi,%eax               ; eax = hi - lo
  400fd6:  mov    %eax,%ecx
  400fd8:  shr    $0x1f,%ecx              ; sign bit (ปัดเศษเข้าหา 0)
  400fdb:  add    %ecx,%eax
  400fdd:  sar    %eax                    ; eax = (hi - lo) / 2
  400fdf:  lea    (%rax,%rsi,1),%ecx      ; mid = lo + (hi - lo) / 2
  400fe2:  cmp    %edi,%ecx
  400fe4:  jle    400ff2
  400fe6:  lea    -0x1(%rcx),%edx         ; mid > x: func4(x, lo, mid-1)
  400fe9:  call   func4
  400fee:  add    %eax,%eax               ;          return 2*r
  ...
  400ff2:  mov    $0x0,%eax
  400ff7:  cmp    %edi,%ecx
  400ff9:  jge    401007                  ; mid == x: return 0
  400ffb:  lea    0x1(%rcx),%esi          ; mid < x: func4(x, mid+1, hi)
  400ffe:  call   func4
  401003:  lea    0x1(%rax,%rax,1),%eax   ;          return 2*r + 1
```

### แนวคิด

แปลง `func4` เป็น C ได้ดังนี้ ซึ่งมีลักษณะเป็น binary search

```c
int func4(int x, int lo, int hi) {
    int mid = lo + (hi - lo) / 2;
    if (mid > x)  return 2 * func4(x, lo, mid - 1);
    if (mid < x)  return 2 * func4(x, mid + 1, hi) + 1;
    return 0;                       // mid == x
}
```

`phase_4` ตรวจเงื่อนไข 3 ข้อ: 0 ≤ x ≤ 14, `func4(x, 0, 14) == 0` และ y == 0

ค่าที่คืนกลับมาเข้ารหัสเส้นทางการค้นหาไว้ คือเมื่อไปทางขวาจะได้บิต 1 และเมื่อไปทางซ้ายจะได้บิต 0 การจะได้ผลเป็น 0 จึงต้อง**ไม่เคยไปทางขวาเลย** ซึ่งตรงที่สุดคือเลือก x ให้เท่ากับ mid ตั้งแต่รอบแรก คือ mid = 0 + (14 − 0) / 2 = **7** จะคืนค่า 0 ทันที (ค่า 3, 1 และ 0 ที่ไปทางซ้ายอย่างเดียวก็ใช้ได้เช่นกัน)

### คำสั่ง GDB

```
(gdb) break *0x40104d          # หยุดหลัง func4 คืนค่า
(gdb) run solution.txt
(gdb) print $eax
$1 = 0
```

ใช้ยืนยันว่า `func4(7, 0, 14)` คืนค่า 0 จริงก่อนจะถึงคำสั่ง `test`

### คำตอบ

```
7 0
```

**เหตุผลที่ผ่าน:** 7 เป็นค่า mid ของช่วง [0, 14] ตั้งแต่รอบแรก `func4` จึงคืน 0 และ y = 0 ตรงตามเงื่อนไข

---

## Phase 5 — ใช้ตัวอักษรเป็น index ของตาราง

### Assembly

```
(gdb) disassemble phase_5
  40107a:  call   string_length
  40107f:  cmp    $0x6,%eax               ; ความยาวต้องเป็น 6
  401082:  je     4010d2
  401084:  call   explode_bomb
  ...
  40108b:  movzbl (%rbx,%rax,1),%ecx      ; c = input[i]
  40108f:  mov    %cl,(%rsp)
  401092:  mov    (%rsp),%rdx
  401096:  and    $0xf,%edx               ; idx = c & 0xF (4 บิตล่าง)
  401099:  movzbl 0x4024b0(%rdx),%edx    ; out[i] = table[idx]
  4010a0:  mov    %dl,0x10(%rsp,%rax,1)
  4010a4:  add    $0x1,%rax
  4010a8:  cmp    $0x6,%rax
  4010ac:  jne    40108b
  4010ae:  movb   $0x0,0x16(%rsp)         ; out[6] = '\0'
  4010b3:  mov    $0x40245e,%esi
  4010b8:  lea    0x10(%rsp),%rdi
  4010bd:  call   strings_not_equal       ; out == "flyers" ?
```

### แนวคิด

```c
if (strlen(input) != 6) explode_bomb();
for (int i = 0; i < 6; i++)
    out[i] = table[input[i] & 0xF];
if (strcmp(out, "flyers") != 0) explode_bomb();
```

ตัวอักษรแต่ละตัวที่ป้อนจะถูกใช้เฉพาะ 4 บิตล่างเป็น index ของตาราง 16 ตัวอักษร จึงต้องย้อนกลับว่าตัวอักษรใน `"flyers"` แต่ละตัวอยู่ที่ index ใดในตาราง แล้วเลือกตัวอักษรที่ 4 บิตล่างตรงกับ index นั้น

### คำสั่ง GDB

```
(gdb) x/s 0x4024b0
0x4024b0 <array.3449>:  "maduiersnfotvbylSo you think you can stop the bomb with ctrl-c, do you?"
(gdb) x/s 0x40245e
0x40245e:  "flyers"
```

ตารางที่ใช้จริงคือ 16 ตัวแรกเท่านั้น คือ `maduiersnfotvbyl` (ข้อความที่ต่อท้ายเป็นแค่ตัวหลอก)

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| table | m | a | d | u | i | e | r | s | n | f | o | t | v | b | y | l |

| ตัวที่ต้องการ | f | l | y | e | r | s |
|---|---|---|---|---|---|---|
| index | 9 | 15 | 14 | 5 | 6 | 7 |
| ตัวอักษรที่ 4 บิตล่างตรงกัน (0x6?) | i (0x69) | o (0x6F) | n (0x6E) | e (0x65) | f (0x66) | g (0x67) |

ยืนยันผลด้วยการหยุดหลัง loop

```
(gdb) break *0x4010b3
(gdb) run solution.txt
(gdb) x/s $rsp+0x10
0x7fffffff9a90:  "flyers"
```

### คำตอบ

```
ionefg
```

(คำตอบอื่นที่มี 4 บิตล่างตรงกันก็ผ่านได้ เช่น `IONEFG` หรือ `9?>567`)

**เหตุผลที่ผ่าน:** ความยาวเป็น 6 และเมื่อนำ 4 บิตล่างของแต่ละตัวไปเปิดตาราง จะได้สตริง `"flyers"` ตรงกับค่าที่เปรียบเทียบ

---

## Phase 6 — เรียงลำดับ linked list

### Assembly (แบ่งเป็น 4 ส่วน)

**ส่วนที่ 1: ตรวจสอบตัวเลขที่ป้อน** (0x40110b–0x401151)

```
  401117:  mov    0x0(%r13),%eax
  40111b:  sub    $0x1,%eax
  40111e:  cmp    $0x5,%eax               ; a[i]-1 <= 5 (unsigned) -> 1 <= a[i] <= 6
  401121:  jbe    401128
  401123:  call   explode_bomb
  ...
  401138:  mov    (%rsp,%rax,4),%eax
  40113b:  cmp    %eax,0x0(%rbp)          ; a[i] != a[j] ทุก j > i
  40113e:  jne    401145
  401140:  call   explode_bomb
```

ตัวเลขทั้ง 6 ตัวต้องอยู่ระหว่าง 1–6 และห้ามซ้ำกัน แปลว่าต้องเป็น **permutation ของ 1–6**

**ส่วนที่ 2: แปลงค่า a[i] = 7 − a[i]** (0x401153–0x40116d)

```
  40115b:  mov    $0x7,%ecx
  401160:  mov    %ecx,%edx
  401162:  sub    (%rax),%edx             ; edx = 7 - a[i]
  401164:  mov    %edx,(%rax)
```

**ส่วนที่ 3: นำ node มาเรียงตาม a[]** (0x40116f–0x4011d2)

```
  401183:  mov    $0x6032d0,%edx          ; head = node1
  401176:  mov    0x8(%rdx),%rdx          ; p = p->next  (เดินไป a[i] ก้าว)
  401188:  mov    %rdx,0x20(%rsp,%rsi,2)  ; ptr[i] = node ลำดับที่ a[i]
  ...
  4011bd:  mov    (%rax),%rdx
  4011c0:  mov    %rdx,0x8(%rcx)          ; ptr[i]->next = ptr[i+1]
  4011d2:  movq   $0x0,0x8(%rdx)          ; ptr[5]->next = NULL
```

**ส่วนที่ 4: ตรวจว่า list เรียงจากมากไปน้อย** (0x4011da–0x4011f5)

```
  4011df:  mov    0x8(%rbx),%rax          ; rax = p->next
  4011e3:  mov    (%rax),%eax             ; eax = p->next->value
  4011e5:  cmp    %eax,(%rbx)             ; p->value >= p->next->value ?
  4011e7:  jge    4011ee
  4011e9:  call   explode_bomb
```

### แนวคิด

จาก offset ที่ใช้ (`(%rdx)` คือค่า และ `0x8(%rdx)` คือ next) โครงสร้างของ node คือ

```c
struct node { int value; int id; struct node *next; };   // ขนาด 16 byte
```

ขั้นตอนทั้งหมดของ phase นี้คือ
1. ป้อน permutation ของ 1–6
2. แปลงแต่ละค่าเป็น `7 − a[i]`
3. ต่อ node ใหม่ตามลำดับ `node[a[0]] → node[a[1]] → …`
4. list ที่ได้ต้อง**เรียงค่า value จากมากไปน้อย**

จึงต้องอ่านค่า value ของทุก node ออกมาก่อน

### คำสั่ง GDB

```
(gdb) x/12gx 0x6032d0
0x6032d0 <node1>:  0x000000010000014c  0x00000000006032e0
0x6032e0 <node2>:  0x00000002000000a8  0x00000000006032f0
0x6032f0 <node3>:  0x000000030000039c  0x0000000000603300
0x603300 <node4>:  0x00000004000002b3  0x0000000000603310
0x603310 <node5>:  0x00000005000001dd  0x0000000000603320
0x603320 <node6>:  0x00000006000001bb  0x0000000000000000
```

แต่ละบรรทัดคือหนึ่ง node: 4 byte ล่างคือ value, 4 byte บนคือ id และ 8 byte ถัดไปคือ next (node6 มี next = 0 จึงเป็นตัวสุดท้าย) สั่ง `x/3dw` ทีละ node เพื่ออ่านเป็นเลขฐานสิบ

| node | value |
|---|---|
| 1 | 332 |
| 2 | 168 |
| 3 | 924 |
| 4 | 691 |
| 5 | 477 |
| 6 | 443 |

ลำดับของ node เมื่อเรียงจากมากไปน้อยคือ **3, 4, 5, 6, 1, 2** แต่ค่าที่ป้อนจะถูกแปลงเป็น 7 − a[i] ก่อน จึงต้องป้อน 7 − (3, 4, 5, 6, 1, 2) = **4, 3, 2, 1, 6, 5**

ยืนยันผลด้วยการหยุดก่อนส่วนที่ 4

```
(gdb) break *0x4011da
(gdb) run solution.txt
(gdb) x/6dw $rsp               # a[] หลังแปลง 7 - a[i]
0x7fffffff9a30:  3  4  5  6
0x7fffffff9a40:  1  2
(gdb) x/6gx $rsp+0x20          # pointer ของ node ที่เรียงแล้ว
0x7fffffff9a50:  0x6032f0 (node3)  0x603300 (node4)
0x7fffffff9a60:  0x603310 (node5)  0x603320 (node6)
0x7fffffff9a70:  0x6032d0 (node1)  0x6032e0 (node2)
```

### คำตอบ

```
4 3 2 1 6 5
```

**เหตุผลที่ผ่าน:** หลังแปลงเป็น 7 − a[i] จะได้ลำดับ node 3 → 4 → 5 → 6 → 1 → 2 ซึ่งมีค่า 924 ≥ 691 ≥ 477 ≥ 443 ≥ 332 ≥ 168 คือเรียงจากมากไปน้อยตามเงื่อนไข

---

## Secret Phase (ส่วนเพิ่มเติม)

ในตอนท้ายของ `bomb.c` มีคำใบ้ว่า *"isn't something... missing?"* เมื่อใช้ `nm bomb` ดูตาราง symbol จะเจอฟังก์ชัน `secret_phase` และ `fun7`

### วิธีเข้าสู่ secret phase

```
(gdb) disassemble phase_defused
  4015d8:  cmpl   $0x6,0x202181(%rip)     ; num_input_strings == 6 ?
  4015f0:  mov    $0x402619,%esi          ; "%d %d %s"
  4015f5:  mov    $0x603870,%edi          ; input_strings + 240
  4015fa:  call   sscanf
  4015ff:  cmp    $0x3,%eax
  401604:  mov    $0x402622,%esi          ; "DrEvil"
  40160e:  call   strings_not_equal
  401630:  call   secret_phase
```

```
(gdb) x/s 0x402619
0x402619:  "%d %d %s"
(gdb) x/s 0x402622
0x402622:  "DrEvil"
(gdb) info symbol 0x603870
input_strings + 240 in section .bss
```

เมื่อผ่านครบ 6 phase แล้ว `phase_defused` จะอ่านบรรทัดที่เก็บไว้ที่ `input_strings + 240` แต่ละบรรทัดมีขนาด 80 byte ดังนั้น 240 / 80 = 3 คือบรรทัด index 3 ซึ่งตรงกับ **Phase 4** โดยอ่านด้วยรูปแบบ `"%d %d %s"` ถ้าสตริงตัวที่สามเป็น `"DrEvil"` ก็จะเรียก `secret_phase`

Phase 4 ใช้ `sscanf` อ่านแค่ `"%d %d"` คำที่ต่อท้ายจึงไม่มีผลกับ phase 4 เอง ผมจึงเปลี่ยนบรรทัดของ Phase 4 เป็น `7 0 DrEvil`

### การวิเคราะห์ secret_phase และ fun7

`secret_phase` แปลงข้อมูลที่ป้อนเป็นตัวเลขด้วย `strtol` แล้วบังคับว่า 1 ≤ n ≤ 1001 จากนั้นเรียก `fun7(0x6030f0, n)` ซึ่งต้องคืนค่า **2**

```c
int fun7(struct tree *t, int v) {
    if (t == NULL)       return -1;
    if (t->value > v)    return 2 * fun7(t->left, v);
    if (t->value == v)   return 0;
    return 2 * fun7(t->right, v) + 1;
}
```

```
(gdb) x/3gx 0x6030f0
0x6030f0 <n1>:   0x24 (36)   left=0x603110   right=0x603130
(gdb) x/3gx 0x603110
0x603110 <n21>:  0x08 (8)    left=0x603190   right=0x603150
(gdb) x/3gx 0x603150
0x603150 <n32>:  0x16 (22)   ...
```

แยก 2 ออกเป็นเส้นทาง: 2 = 2 × **1** (ไปซ้ายที่ n1), 1 = 2 × **0** + 1 (ไปขวาที่ n21) และ 0 คือเจอค่าที่ n32 เส้นทางจึงเป็น n1 (36) → ซ้าย → n21 (8) → ขวา → n32 (**22**)

### คำตอบ

```
22
```

**เหตุผลที่ผ่าน:** 22 < 36 จึงไปทางซ้าย, 22 > 8 จึงไปทางขวา แล้วเจอ 22 ที่ n32 ได้ค่า fun7 = 2 × (2 × 0 + 1) = 2

---

## เครื่องมือที่ใช้ประกอบ

| คำสั่ง | ใช้ทำอะไร |
|---|---|
| `objdump -d bomb` | ดู assembly ของทุกฟังก์ชันโดยไม่ต้องรันโปรแกรม |
| `nm bomb` | ดูรายชื่อฟังก์ชันและตัวแปร global จึงพบ `secret_phase`, `fun7`, `node1`–`node6` |
| `strings bomb` | หาข้อความที่อ่านได้ภายในไฟล์ (ช่วยยืนยัน phase 1 และพบคำว่า `DrEvil`) |
| `gdb` (`break`, `run`, `x`, `print`, `disassemble`) | วิเคราะห์ขณะโปรแกรมทำงาน และยืนยันค่าที่อยู่ในหน่วยความจำและ register |

## สิ่งที่ได้เรียนรู้

- **Calling convention ของ x86-64:** การรู้ว่า `%rdi` และ `%rsi` คืออาร์กิวเมนต์ ช่วยให้ระบุได้ทันทีว่าฟังก์ชันใดเปรียบเทียบข้อมูลอะไรกับอะไร
- **รูปแบบที่คอมไพเลอร์สร้างขึ้น:** loop ที่ใช้ pointer (phase 2), jump table จาก `switch` (phase 3), การหารด้วย 2 แบบปัดเศษเข้าหา 0 ด้วย `shr` + `add` + `sar` (phase 4) และ linked list ที่ใช้ offset `0x8` เป็น next (phase 6)
- **การเปรียบเทียบแบบ unsigned (`ja`, `jbe`):** ใช้ตรวจช่วง 0 ≤ x ≤ N ได้ด้วยคำสั่งเดียว เพราะค่าลบจะกลายเป็นค่า unsigned ที่ใหญ่มาก
- **มุมมองด้านความปลอดภัย:** แม้ไม่มี source code แต่ binary ที่ไม่ได้ strip ก็ยังเปิดเผยชื่อฟังก์ชันและข้อความลับให้ผู้โจมตีเห็นได้ทั้งหมด การซ่อนข้อมูลลับไว้ใน binary จึงไม่ใช่การป้องกันที่ได้ผล
