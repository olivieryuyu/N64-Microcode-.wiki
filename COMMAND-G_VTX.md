**COMMAND G_VTX**

Header of the command: 0x06

Function: On contrary of Fast3D, the vertices are not loaded by this command in DMEM (Data Memory) of the RSP. It has to be done first with a G_MOVEMEM command. This command computes from the vertices loaded in a buffer in DMEM the vertexes information required when G_TRI1 or G_STRI1 commands are used and store such information in another buffer in DMEM.

The main computations done by G_VTX are:

1)    Multiply vertices with ModelViewProjection matrix
2)    Determine the outcodes of the vertex for clipping (https://en.wikipedia.org/wiki/Cohen-Sutherland_algorithm)
4)    Normalized device coordinates (divide everything by W)
5)    Transform clip coordinates to screen coordinates, including perspective correction (viewport transformation)
6)    Calculate fog where necessary
7)    Store results in the DMEM.

Main difference with FAST3D is that lighting or texture coordinates are not computed by this command.

Related GBI macros:

gSPVertex macro is the very same function than in Fast3D.

    gSPVertex(Gfx *gdl, Vtx *v, u32 n, u32 v0)

    gsSPVertex(         Vtx *v, u32 n, u32 v0)

pkt
    the display list pointer. 
v
    the segment address of vertex list. 
n
    the number of vertices (1~32) 
v0
    Starting index in vertex buffer where vertices are to be stored (0~31)

However gSPVertex is actually an emulation of the Fast3D GBI macro. It is actually composed of two commands, one G_MOVEMEM command, in order to retrieve from RDRAM the data from RDRAM and one G_VTX, in order to perform the computation as explained above.

New macros were defined when it comes to load the vertices or compute vertexes.

The below macro loads vertices in DMEM.

gSPLoadVertices(pkt, v, n, d)
gsSPLoadVertices(v, n, d) 

pkt
    the display list pointer. 
v
    the segment address of vertex list. 
n
    the number of vertices (1~32)

d:  dma wait on or off (decription of this flag in command G_MOVEMEM)

The below macro computes from vertices loaded in DMEM the vertex information used by TRI commands.

gSPTransformVertices(pkt, n, v0)
gsSPTransformVertices(n, v0)

pkt
    the display list pointer.
n
    the number of vertices (1~32) on which computation should be done.
v0
    Starting index in vertex buffer where vertices are to be stored (0~31)