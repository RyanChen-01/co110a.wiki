# 第三周作業

## HalfAdder
```hdl
CHIP HalfAdder {
    IN a, b;    // 1-bit inputs
    OUT sum,    // Right bit of a + b 
        carry;  // Left bit of a + b

    PARTS:
    // Put you code here:
    And(a=a,b=b,out=carry);
    Xor(a=a,b=b,out=sum);
}
```

## FullAdder
```hdl
CHIP FullAdder {
    IN a, b, c;  // 1-bit inputs
    OUT sum,     // Right bit of a + b + c
        carry;   // Left bit of a + b + c

    PARTS:
    // Put you code here:
    Xor(a=a,b=b,out=outab1);
    Xor(a=outab1,b=c,out=sum);
    
    And(a=a,b=b,out=outab2);
    And(a=a,b=c,out=outac1);
    And(a=b,b=c,out=outbc1);

    Or(a=outab2,b=outac1,out=out1);
    Or(a=out1,b=outbc1,out=carry);
    
}
```

## Adder16
```hdl
CHIP Add16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
   // Put you code here:
   FullAdder(a=a[0] ,b=b[0], c=false, carry=a0, sum=out[0]);
   FullAdder(a=a[1] ,b=b[1], c=a0, carry=a1, sum=out[1]);
   FullAdder(a=a[2] ,b=b[2], c=a1, carry=a2, sum=out[2]);
   FullAdder(a=a[3] ,b=b[3], c=a2, carry=a3, sum=out[3]);
   FullAdder(a=a[4] ,b=b[4], c=a3, carry=a4, sum=out[4]);
   FullAdder(a=a[5] ,b=b[5], c=a4, carry=a5, sum=out[5]);
   FullAdder(a=a[6] ,b=b[6], c=a5, carry=a6, sum=out[6]);
   FullAdder(a=a[7] ,b=b[7], c=a6, carry=a7, sum=out[7]);
   FullAdder(a=a[8] ,b=b[8], c=a7, carry=a8, sum=out[8]);
   FullAdder(a=a[9] ,b=b[9], c=a8, carry=a9, sum=out[9]);
   FullAdder(a=a[10] ,b=b[10], c=a9, carry=a10, sum=out[10]);
   FullAdder(a=a[11] ,b=b[11], c=a10, carry=a11, sum=out[11]);
   FullAdder(a=a[12] ,b=b[12], c=a11, carry=a12, sum=out[12]);
   FullAdder(a=a[13] ,b=b[13], c=a12, carry=a13, sum=out[13]);
   FullAdder(a=a[14] ,b=b[14], c=a13, carry=a14, sum=out[14]);
   FullAdder(a=a[15] ,b=b[15], c=a14, carry=a15, sum=out[15]);
}
```

## Inc16
```hdl
CHIP Inc16 {
    IN in[16];
    OUT out[16];

    PARTS:
   // Put you code here:
    HalfAdder(a=in[0],b=true,sum=out[0],carry=c1);
    HalfAdder(a=in[1],b=c1,sum=out[1],carry=c2);
    HalfAdder(a=in[2],b=c2,sum=out[2],carry=c3);
    HalfAdder(a=in[3],b=c3,sum=out[3],carry=c4);
    HalfAdder(a=in[4],b=c4,sum=out[4],carry=c5);
    HalfAdder(a=in[5],b=c5,sum=out[5],carry=c6);
    HalfAdder(a=in[6],b=c6,sum=out[6],carry=c7);
    HalfAdder(a=in[7],b=c7,sum=out[7],carry=c8);
    HalfAdder(a=in[8],b=c8,sum=out[8],carry=c9);
    HalfAdder(a=in[9],b=c9,sum=out[9],carry=c10);
    HalfAdder(a=in[10],b=c10,sum=out[10],carry=c11);
    HalfAdder(a=in[11],b=c11,sum=out[11],carry=c12);
    HalfAdder(a=in[12],b=c12,sum=out[12],carry=c13);
    HalfAdder(a=in[13],b=c13,sum=out[13],carry=c14);
    HalfAdder(a=in[14],b=c14,sum=out[14],carry=c15);
    HalfAdder(a=in[15],b=c15,sum=out[15]);
}
```
ps.遞增器功能是+1，這裡可以把Half-Adder的b當成進位位元，
而第一個Half-Adder的輸入b要永遠為1，這樣才能使整個電路+1
參考:https://tomorrow0w0.gitbooks.io/nand2tetris-homework/content/chapter2/Inc16.html

![](https://github.com/RyanChen-01/co110a/blob/master/%E8%A8%88%E7%AE%97%E6%A9%9F%E7%B5%90%E6%A7%8B%E5%9C%96%E7%89%87/wee3.1.jpg)
![](https://github.com/RyanChen-01/co110a/blob/master/%E8%A8%88%E7%AE%97%E6%A9%9F%E7%B5%90%E6%A7%8B%E5%9C%96%E7%89%87/week3.2.jpg)
