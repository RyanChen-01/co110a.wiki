# 第六周

## RAM64
```hdl
/**
 * Memory of 64 registers, each 16 bit-wide. Out holds the value
 * stored at the memory location specified by address. If load==1, then 
 * the in value is loaded into the memory location specified by address 
 * (the loaded value will be emitted to out from the next time step onward).
 */

CHIP RAM64 {
    IN in[16], load, address[6];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load,sel=address[0..2],a=z1,b=z2,c=z3,d=z4,e=z5,f=z6,g=z7,h=z8);

    Ram8(in=in,load=z1,address=address[3..5],out=o1);
    Ram8(in=in,load=z2,address=address[3..5],out=o2);
    Ram8(in=in,load=z3,address=address[3..5],out=o3);
    Ram8(in=in,load=z4,address=address[3..5],out=o4);
    Ram8(in=in,load=z5,address=address[3..5],out=o5);
    Ram8(in=in,load=z6,address=address[3..5],out=o6);
    Ram8(in=in,load=z7,address=address[3..5],out=o7);
    Ram8(in=in,load=z8,address=address[3..5],out=o8);

    Mux8Way16(=o1,b=o2,c=o3,d=o4,e=o5,f=o6,g=o7,h=o8,sel=address[0..2],out=out);
}
```
## RAM512
```hdl
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];

    PARTS:
    // Put your code here:
    CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load,sel=address[9..11],a=z1,b=z2,c=z3,d=z4,e=z5,f=z6,g=z7,h=z8);
    RAM64(in=in,load=z1,address=address[0..8],out=out1);
    RAM64(in=in,load=z2,address=address[0..8],out=out2);
    RAM64(in=in,load=z3,address=address[0..8],out=out3);
    RAM64(in=in,load=z4,address=address[0..8],out=out4);
    RAM64(in=in,load=z5,address=address[0..8],out=out5);
    RAM64(in=in,load=z6,address=address[0..8],out=out6);
    RAM64(in=in,load=z7,address=address[0..8],out=out7);
    RAM64(in=in,load=z8,address=address[0..8],out=out8);
    Mux8Way16(a=out1,b=out2,c=out3,d=out4,e=out5,f=out6,g=out7,h=out8,sel=address[9..11],out=out);
```
## RAM4K
```hdl
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load,sel=address[9..11],a=z1,b=z2,c=z3,d=z4,e=z5,f=z6,g=z7,h=z8);
    RAM512(in=in,load=z1,address=address[0..8],out=out1);
    RAM512(in=in,load=z2,address=address[0..8],out=out2);
    RAM512(in=in,load=z3,address=address[0..8],out=out3);
    RAM512(in=in,load=z4,address=address[0..8],out=out4);
    RAM512(in=in,load=z5,address=address[0..8],out=out5);
    RAM512(in=in,load=z6,address=address[0..8],out=out6);
    RAM512(in=in,load=z7,address=address[0..8],out=out7);
    RAM512(in=in,load=z8,address=address[0..8],out=out8);
    Mux8Way16(a=out1,b=out2,c=out3,d=out4,e=out5,f=out6,g=out7,h=out8,sel=address[9..11],out=out);
}
```
## RAM16K
```hdl
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux4Way(in=load,sel=address[12..13],a=z1,b=z2,c=z3,d=z4);
    RAM4K(in=in,load=z1,address=address[0..11],out=o1);
    RAM4K(in=in,load=z2,address=address[0..11],out=o2);
    RAM4K(in=in,load=z3,address=address[0..11],out=o3);
    RAM4K(in=in,load=z4,address=address[0..11],out=o4);
    Mux4Way16(a=o1,b=o2,c=o3,d=o4,sel=address[12..13],out=out);
}
```
## PC
```hdl
/**
 * A 16-bit counter with load and reset control bits.
 * if      (reset[t] == 1) out[t+1] = 0
 * else if (load[t] == 1)  out[t+1] = in[t]
 * else if (inc[t] == 1)   out[t+1] = out[t] + 1  (integer addition)
 * else                    out[t+1] = out[t]
 */

CHIP PC {
    IN in[16],load,inc,reset;
    OUT out[16];

    PARTS:
    // Put your code here:
    Inc16(in=ol,out=out1);

    Mux16(a=ol,b=ou1,sel=inc,out=out2);
    Mux16(a=out2,b=in,sel=load,out=out3);
    Mux16(a=out3,b[0..15]=false,sel=reset,out=out4);

    Register(in=out4,load=true,out=out,out=ol);
}
```
註:RAM由於都差不多所以畫一個代表
![](https://github.com/RyanChen-01/co110a/blob/master/%E8%A8%88%E7%AE%97%E6%A9%9F%E7%B5%90%E6%A7%8B%E5%9C%96%E7%89%87/week6.jpg)