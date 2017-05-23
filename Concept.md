As every image (one per wall and one per eye) is rendered by an own pc, we had to find a way how to synchronize them over a LAN. To achieve a precise but also fast synchronization, we used to basic concepts.

## Framelocking / Lockstep

The lockstep algorithm is a wide known method for synchronizing without having to exchange the translation/rotation/scale of every object in every frame. The basic idea is to just synchronize all input values like mouse position, current time, delta time etc. and as on every machine runs the same code, the rendered output will also be the same, if the calculations are fully deterministic.

Here you can see what happens in every frame:

![](https://github.com/thechosi/CAVE/blob/master/documentation/images/synchronization/0.jpg)

At the very beginning of every frame the server sends all input values which are necessary for rendering the next frame to the clients. The clients wait until they have received the input values and then start to render. 

At the end of every frame the client sends a package back to the server that he has successfully rendered the scene. After  the server has received this message from every client, it starts with the next frame.

In this way we make sure clients render the same state in every frame by just synchronizing a small bundle of input values. Also this method automatically ensures that the rendering speed is nearly the same on all machines.

The only problem is that this works only if the rendering process is fully deterministic which is not true for Unity games. The whole physics calculation is totally random and there is now way to synchronize its random seeds.

### Speed


## Unity Network API

To also synchronize all physics we used the Unity High Level Network API. By using NetworkTransform components it is possible to synchronize object transformations asynchronously over the network.

In this concept the server sends at a specific rate the transformation of all objects with NetworkTransform components to all clients. These check at the end of every frame if they have received new transform messages and update their object transformations accordingly.

The big advantage of this system is that it can synchronize a big number of objects without disturbing the rendering speed. The disadvantage is that in this way physics are not synchronized in every frame which means that their movement is not as fluently on clients as it is on the server.

## Conclusion

To get the best out of both worlds, we use both concepts in our project. In this way we get frame-wise synchronization, but also synchronization of rigid body objects.

## Class diagram

In the next image you can see the class structure which manages the described synchronization:

![](https://github.com/thechosi/CAVE/blob/master/documentation/images/synchronization/1.jpg)
