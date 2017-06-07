# Collision & Trigger

As we need to manually synchronize transformations of rigidbodies, we also need to synchronize collision and trigger events.

## Adjust your project

### Add NetworkIdentity components

### Dynamically created objects


## What does not work?


## How it works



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
