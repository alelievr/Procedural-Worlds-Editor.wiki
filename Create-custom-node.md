## Custom Node

To create a new node, go to `Assets > Create > ProceduralWorlds > Node C# Script`:
![Context menu image](https://image.noelshack.com/fichiers/2018/13/3/1522247538-screen-shot-2018-03-28-at-4-31-31-pm.png)

When you validate the name of the script, it'll create two C# files, a Node class:

``` csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using ProceduralWorlds.Core;

namespace ProceduralWorlds.Nodes
{
	public class MyCustomNode : BaseNode
	{

		//Called only when the node is created (not when it is enabled/loaded)
		public override void OnNodeCreation()
		{
			name = "Custom name";
		}

		public override void OnNodeEnable()
		{
			//initialize here all unserializable datas used for GUI (like Texture2D, ...)
		}

		public override void OnNodeProcess()
		{
			//write here the process which take inputs, transform them and set outputs.
		}
		
	}
}
```

And it's attached editor:
```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEditor;
using ProceduralWorlds.Core;
using ProceduralWorlds.Nodes;

namespace ProceduralWorlds.Editor
{
	[CustomEditor(typeof(MyCustomNode))]
	public class MyCustomNodeEditor : BaseNodeEditor
	{
		MyCustomNode	node;

		string propUpdateKey = "MyCustomNode key";

		public override void OnNodeEnable()
		{
			//initialize here all unserializable datas used for GUI (like Texture2D, ...)

			node = target as MyCustomNode;
			
			delayedChanges.BindCallback(propUpdateKey, (unused) => { NotifyReload(); });
		}

		public override void OnNodeGUI()
		{
			//write here the process which take inputs, transform them and set outputs.

			EditorGUILayout.LabelField("Nothing here");
		}
		
	}
}
```

## The node class

The node class file comes with some default code and some comments to help you starting. The default overwritten methods are:

name | description
--- | ---
`OnNodeCreation()` | Called only once, when your node is created. Only initialize variables that needs to have a default value not overwritten when the node is enabled.  
`OnNodeEnable()` | Called when the node is loaded (equivalent to [ScriptableObject.OnEnable](https://docs.unity3d.com/ScriptReference/ScriptableObject.OnEnable.html)). 
`OnNodeProcess()` | Called every times the graph is processes (when a chunk is requested by the chunk loader or when the editor is updated).  

Furthemore, you can overload these methods:

name | description
--- | ---
`OnNodeDisable()` | Equivalent to [ScriptableObject.OnDisable](https://docs.unity3d.com/ScriptReference/ScriptableObject.OnDisable.html). 
`OnNodeProcessOnce()` | Called during the ProcessOnce phase of the graph ([more information here](https://github.com/alelievr/Procedural-Worlds-Editor/wiki/Graph-process-phases)).  
`OnNodeAnchorLink(string propName, int index)` | Called when an input / output is linked to the node. the propName parameter is the name of the linked variable, the index is only used for [PWArray](https://github.com/alelievr/Procedural-Worlds-Editor/wiki/PWArray).
`OnNodeAnchorUnlink(string propName, int index)` | Called when a link connected to an input / output of the node is removed.  

## The node editor

## ⚠️  Important !
All node types must be registered in the `allNodeTypeList` field in the `NodeTypeProvider` class, if your node type is not in this list, you'll have errors during the graph process phase.
So just add the type of your node like this:
```csharp
[System.NonSerializedAttribute]
List< Type > allNodeTypeList = new List< Type > {
	typeof(PWNodeSlider),
	typeof(PWNodeAdd),
	typeof(PWNodeDebugLog),
	...
	typeof(PWNodeYourClass),
}
```
Also, if you want your node to be inside the node selector, you'll also need to add your node to the `nodeInfoList` list, like this:
```csharp
static List< NodeTypeInfoList > nodeInfoList = new List< NodeTypeInfoList >
{
    new NodeTypeInfoList(
    new NodeTypeInfoList(WorldGraph | BiomeGraph, "Primitive types", ColorSchemeName.Alizarin,
        "Slider", typeof(NodeSlider),
        "Constant", typeof(NodeConstant),
        ...
        "Custom node", typeof(MyCustomNode), //here
    ),
    ...
```
You can whether add it to an existing category or create a new one, in that case you must specify in which graph it'll be available, the name of this category and the color scheme used for these nodes.

## Function call order

+ OnNodeCreate() 
+ OnNodeEnable()
+ OnNodeProcessOnce()
+ OnNodeProcess()
