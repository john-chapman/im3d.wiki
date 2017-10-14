## Layers

Layers permit the application to group primitives. Each layer results in a separate call to the draw callback, which gives the application opportunity to modify the draw state on a per-layer basis.

As with other draw state the layer ID is controlled by a stack:

```C++
PushLayerId(MakeId("Foo"));
	// primitives drawn here belong to layer "Foo"
PopLayerId();

// primitives drawn here belong to the default layer (ID 0)

PushLayerId(MakeId("Foo"));
	// passing the same ID again draws to the same layer
PopLayerId();
```

### Sorting

Layers can be used to achieve simple, coarse-grained sorting. Layers are drawn in the order which the application declares them, hence layers may be pre-declared to define a layer ordering as follows:

```C++
// set the layer order
PushLayerId(MakeId("First"));  PopLayerId();
PushLayerId(MakeId("Second")); PopLayerId();
PushLayerId(MakeId("Third"));  PopLayerId();
	
// draw to layers in any order
PushLayerId(MakeId("Second"));
	// ...
```

### Draw

Within the application-defined draw callback, the current layer may be used as follows:

```C++
void Im3d_Draw(const DrawList& _drawList)
{
	if (_drawList.m_layerId == MakeId("Foo")) {
	 // modify draw state per-layer (e.g. enable depth test)
	}
	// ...
```