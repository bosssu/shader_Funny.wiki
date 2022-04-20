This time I mainly use the shader to generate a funnel-shaped water whirlpool. The final effect is as follows:

![v2-6fb7b9f21b063609b809eb6db131a916_b](https://user-images.githubusercontent.com/20857441/164225056-80e6fd18-c6ef-44ca-aa1c-f9dffb44e16b.jpg)

video link: https://youtu.be/d6nWrG0Osx0

The main principle is to use the shader to offset the vertices of the mesh downwards according to the distance between the vertex and the center of the vortex. By twisting the vertices around the center of the vortex in the y-axis direction, we achieve our vortex effect this time. Of course, to achieve the effect of the above picture, some operations such as grabpass need to be added.

I actually wrote three. One basic and two more complex.

See the schematic diagram below:

![image](https://user-images.githubusercontent.com/20857441/164225274-fc3ebe5f-46f1-462b-9436-dece576fab9b.png)

d: distance from mesh vertex of P to vortex center O, r: vortex radius

![image](https://user-images.githubusercontent.com/20857441/164225791-5527811e-2262-41c9-96bc-8611bcb6f46b.png)

It can be seen that the arc surface of the vortex can be formed by using s^2

![image](https://user-images.githubusercontent.com/20857441/164225977-37d55203-4ac5-4841-a486-0aa7f9b853ab.png)

dep: the distance that the vertex is offset downward (the vortex sinks), s^2 forms an arc surface

As can be seen from the above three schematic diagrams, we mainly require the dep (vertex downward offset) corresponding to each vertex.
For the specific process, see the following core code:

![image](https://user-images.githubusercontent.com/20857441/164226651-4a4b77a4-779d-47a3-93b6-62ca402d614a.png)

vertex offset

![image](https://user-images.githubusercontent.com/20857441/164226855-cb3333e7-2b7a-4c06-862c-ad2a2eebafc6.png)

The real vortex will be distorted along the y-axis

![image](https://user-images.githubusercontent.com/20857441/164226947-e2f23bd3-4259-4d29-ba72-f578572811cb.png)

final effect

Shader source code, key parts are commented, have fun!: https://github.com/bosssu/shader_Funny/tree/main/Assets/Samples/Voxtex
