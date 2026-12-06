# Previz asset models — reusable 3D proxies per asset (img2threejs convention)

A previz scene entry can point at a **model factory** instead of a SHAPE_KIT silhouette:

```json
{"id":"nelare","model":"nelare","color":"#a04636","scale":1.8,"billboard":false,"keys":[{"t":0,"pos":[0,0,0]}]}
```

`model` is a slug. The factory lives at `<workspace>/previz/models/<slug>.model.js` and is
embedded into the single `.previz.html` at bake time (JSON block `application/previz-models`),
so the file stays standalone and recover() re-embeds it from the registry.

## Factory contract (exact)

The file contains ONE plain **function expression** (no `export`, no `import` — the player
supplies THREE and resolves no modules):

```js
function (THREE, spec) {
  // spec = the normalized scene entry: {id, model, color, scale, keys, params…}
  const group = new THREE.Group();
  // Build geometry procedurally. MeshBasicMaterial only — the previz stage has no lights,
  // flat vector look (Another World style). Read spec.color to tint.
  const body = new THREE.Mesh(new THREE.CapsuleGeometry(0.35, 1, 4, 12),
    new THREE.MeshBasicMaterial({ color: new THREE.Color(spec.color ?? "#c8bfae") }));
  group.add(body);
  return {
    group,
    // Optional rig driver: called every frame with the SAMPLED actor state
    // (pos, rot, flip, params{}, plus scene time t). Move/rotate YOUR OWN parts only —
    // the player owns group.position / rotation.y / scale (incl. flip).
    animate(actor, t) {
      body.rotation.z = Math.sin(t * 6) * 0.08;            // e.g. walking bob
      // hinge wings from keyframed params: wing.rotation.z = partAngle-style values
    },
  };
}
```

Rules:
- Group origin = the actor's world point (feet at y=0 is the convention: build upward).
- Units are metres; `scale` multiplies the whole group — design roughly life-size.
- Hinge animation for kit actors uses `params`; factories should read the same
  `actor.params` names (e.g. `flap`, `legs`) so scene JSON wording stays interchangeable.
- `billboard:false` for real 3D models (billboard mirrors a flat silhouette; it distorts a
  volume). Authors must write it explicitly on model entries.
- Player fallback when the slug has no factory: console warning + rectangle proxy; bake
  refuses (400 listing the slugs) — save factories before baking.

## Authoring loop (this is img2threejs in miniature)

The full upstream project is cloned at `<workspace>/img2threejs` (Apache-2.0; read its
`SKILL.md` for the staged sculpt-spec + quality-gate method — profile `character` exists).
For previz proxies, run its spirit inline:

1. `read_image` the asset's APPROVED reference photos (head/body/frontal/side; see the
   asset's footage/images library tags) — never model from the name alone.
2. Write the factory by hand (minimum working geometry: silhouette first, then parts).
3. Save it: `POST /api/previz/models {"slug":"nelare","code":"function (THREE, spec) {…}"}`
   (or write the file directly under `previz/models/`).
4. Bake a test scene that uses it and render a short playblast
   (`POST /api/previz/scene` → `POST /api/previz/render` → poll), then **read every
   extracted frame** — compare shape/proportions against the reference images, fix the
   factory, re-bake. Two or three gated rounds is normal; ship when the silhouette reads.
5. Keep a sidecar `previz/models/<slug>.model.md` (memory rule): which reference images
   (abs paths) drove it, what the rig params mean, date, lineage of fixes.

Dev/test factories may live in `previz/models/` freely; when the human asks, also register
the model file on the asset (file_key `previz_model`) so it travels with the cast.
