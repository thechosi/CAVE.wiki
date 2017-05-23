To integrate CAVE support into your Unity application there are a few steps to do:

## 1. Integrate our package

Import our unity package into to your project

_TODO: Add path to package_

## 2. Add NodeManager

In the directory Assets/Cave/Prefabs you should find a prefab called NodeManager. Please add this prefab to your scene.

## 3. Adjust script execution order

Make sure the script Cave.Synchronizer is executed before all other scripts: In Unity go to Edit -> Project Settings -> Script Execution Order. Now add the script Cave.Synchronizer and set its value to e.q. -100.

## 4. Adjust your scripts

Make sure you are using the synchronized input values in your scripts.

_TODO: Add table_

## 5. Customize CAVE config

After building your project you can configure how your project should look like in the CAVE. See the [config tool documentation](https://github.com/thechosi/CAVE/wiki/ConfigTool) for further details how to do this.