# 第九周
## Memory
```hdl
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    Not(in=address[14],out=out1);
    And(a=out1,b=load,out=a1);
    RAM16k(in=in,load=a1,address=address[0..13],out=out2);

    And(a=address[14],b=load,out=a2);
    Not(in=address[13],out=out3);
    And(a=a2,b=out3,out=out4);
    Screen(in=in,load=out4,address=address[0..12],out=out5);

    Keyboard(out=out6);

    Mux16(a=out5,b=out6,sel=address[13],out=z1);
    Mux16(a=out2,b=z1,sel=address[14],out=out);
}
```
![](https://github.com/RyanChen-01/co110a/blob/master/%E8%A8%88%E7%AE%97%E6%A9%9F%E7%B5%90%E6%A7%8B%E5%9C%96%E7%89%87/week9.jpg)
## computer
```hdl
CHIP Computer {

    IN reset;

    PARTS:
    // Put your code here:
    ROM32K(address=pc, out=instruction);
    CPU(inM=memOut, instruction=instruction, reset=reset, outM=outM, writeM=writeM, addressM=addressM, pc=pc);
    Memory(in=outM, load=writeM, address=addressM, out=memOut);
}
```

複製之資料來源:https://github.com/havivha/Nand2Tetris/blob/master/05/Computer.hdl
