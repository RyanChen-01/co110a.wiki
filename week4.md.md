# 第四周
## Alu
```hdl
CHIP ALU {
    IN  
        x[16], y[16],  // 16-bit inputs        
        zx, // zero the x input?
        nx, // negate the x input?
        zy, // zero the y input?
        ny, // negate the y input?
        f,  // compute out = x + y (if 1) or x & y (if 0)
        no; // negate the out output?

    OUT 
        out[16], // 16-bit output
        zr, // 1 if (out == 0), 0 otherwise
        ng; // 1 if (out < 0),  0 otherwise

    PARTS:
   // Put you code here:
   Mux16(a=x, b=false, sel=zx, out=out1);
   Not16(in=out1, out=out2);
   Mux16(a=out1, b=out2, sel=nx, out=outx);

   Mux16(a=y, b=false, sel=zy, out=out3);
   Not16(in=out3, out=out4);
   Mux16(a=out3, b=out4, sel=ny, out=outy);

   And16(a=outx, b=outy, out=outxy1);
   Add16(a=outx, b=outy, out=outxy2);
   Mux16(a=outxy1, b=outxy2, sel=f, out=out5);
   Not16(in=out5, out=out6);
   Mux16(a=out5, b=out6, sel=no, out=out,out[0..7]=out7, out[8..15]=out8, out[15]=ng);

   Or8Way(in=out7,out=t1);
   Or8Way(in=out8,out=t2);
   Or(a=t1, b=t2, out=t3);
   Not(in=t3, out=zr);

}
```
![](https://github.com/RyanChen-01/co110a/blob/master/%E8%A8%88%E7%AE%97%E6%A9%9F%E7%B5%90%E6%A7%8B%E5%9C%96%E7%89%87/week4.jpg)