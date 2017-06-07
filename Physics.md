# Physics

## Adjust your scene

### Add NetworkIdentity components

Add a NetworkIdentity component to every game object whose transformation should be synchronized (The game object must also have a rigid body component!). This will synchronize the local position, rotation an scale of the object across all nodes (only if one of them changed). 

**Be careful: Do not sync too many objects as their transformations are synced every frame they change.**

## How it works

At the beginning of every Update() call the master sends the transformation of all objects which have changed in the last Unity physics computation to all slaves. 

### Package

| InputTransformationMessage |
|---|
| int transformLength |
| Transform[] transforms |

### Subpackages

| Transform |
|---|
| uint networkId |
| Vector3 localPosition |
| Vector3 localEulerAngles |
| Vector3 localScale |

| Vector3 |
|---|
| float x |
| float y |
| float z |
