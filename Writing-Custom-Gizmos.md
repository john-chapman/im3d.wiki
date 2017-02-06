The following skeleton code shows how gizmo behaviors usually work:

```C++
Context& ctx = GetContext();
const AppData& appData = ctx.getAppData();
Ray ray(appData.m_cursorRayOrigin, appData.m_cursorRayDirection);
float tr;
bool intersects = // intersect ray with the gizmo primitive and get tr
Vec3 intersection = ray.m_origin + ray.m_direction * tr; // world space intersection

if (gizmoId == ctx.getActiveId()) {  // gizmo is active
	if (ctx.isKeyDown(Action_Select)) {
	  // interaction is ongoing, update outputs, etc.
	} else {
	  // interaction stopped, deactivate the gizmo (return to a hot state)
		ctx.setActiveId(Id_Invalid);
	}

} else if (gizmoId == ctx.getHotId()) {  // gizmo is hot
	if (intersects) {
	 // hot state is valid, can make active
		if (ctx.isKeyDown(Action_Select)) {
			ctx.setActiveId(gizmoId);
		}
	} else {
	 // return to a cold state
		resetId();
	}
	
} else {  // gimo is cold
	float depth = Length2(intersection - appData.m_viewOrigin); // required to handle occlusion
	ctx.makeHot(gizmoId, depth, intersects);
}

```
