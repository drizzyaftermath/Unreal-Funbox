# Tripo ➜ Unreal: getting your models into a level

This is the "I made a cool thing in Tripo, now I want to run around it" guide. It takes about 5 minutes per model once you've done it twice.

---

## 1. Export from Tripo

1. Open your model in Tripo and click **Download / Export**.
2. Pick **GLB** as the format. (FBX also works. GLB is the easiest because the textures are packed inside one file.)
3. If Tripo offers a **face count / polycount** option, pick something medium. Huge models make the editor slow.
4. Save it into this repo at:

   ```
   SourceModels/Tripo/<model_name>/<model_name>.glb
   ```

   Use simple names with no spaces, like `wobbly_mushroom`.

> Animated character from Tripo (rigged)? Use **FBX** for those. Static props (rocks, trees, furniture, statues) are perfect as GLB.

## 2. Import into Unreal

1. Open the Funbox project.
2. In the **Content Browser**, go to `Content/Funbox/Models/` (right-click → **New Folder** to make it if it isn't there).
3. Make a folder for the model, e.g. `wobbly_mushroom`, and open it.
4. **Drag the `.glb` file from your file explorer into the Content Browser.**
5. An import window pops up. The defaults are fine. Click **Import**.

You'll get a few new items: a **Static Mesh** (the shape), plus a **Material** and **Textures** (the look).

## 3. Put it in the level

Drag the **Static Mesh** from the Content Browser into the viewport. Press **Play** (the green ▶ button, or Alt+P) and go say hi to it.

## 4. Quick fixes for common surprises

### "I walk straight through it" (no collision)

GLB models often import without collision. Fix it once and every copy of the model gets it:

1. Double-click the **Static Mesh** to open the mesh editor.
2. For simple shapes: top menu **Collision → Add Box Simplified Collision** (or Sphere / Capsule).
3. For lumpy shapes you want to climb on: in the **Details** panel, find **Collision Complexity** and set it to **Use Complex Collision As Simple**. (Great for test levels, a bit slower, don't use it on things that simulate physics.)
4. Click **Save**.

Tip: in the mesh editor, the **Collision** button in the toolbar shows the green collision outline so you can check it.

### "It's tiny" or "it's gigantic"

The Third Person character is about **180 units (cm) tall**. Put your model next to it to compare.

- To fix just one copy: select it in the level and change **Scale** in the Details panel.
- To fix it everywhere: open the Static Mesh, find **Import Settings → Import Uniform Scale** (or **Build Scale** under LOD0 Build Settings), change it, and click **Reimport**.

### "It's floating" or "it's half underground"

Tripo usually puts the model's pivot (its "handle") in the middle instead of at the feet.
Quick fix: just move it up or down in the level. The **End** key drops a selected object onto the floor.
Proper fix: **Modeling Mode** (top-left mode dropdown) → **XForm → Pivot** → set it to the bottom → **Accept**.

### "It looks dull / grey / too shiny"

Double-click the Material that came with the model. Usually the textures are fine and the level is just dark. Try adding a **Directional Light** and **Sky Atmosphere** (or start from a level that already has them).

### "The editor got slow"

Your model has a lot of triangles. Right-click the Static Mesh → **Nanite → Enable**. Unreal will then handle the detail for you.

## 5. Save your progress

- In Unreal: **File → Save All** (Ctrl+Shift+S).
- In GitHub Desktop: commit with a message like "Add wobbly mushroom" and push.

---

### Checklist for each new model

- [ ] Exported GLB from Tripo into `SourceModels/Tripo/<name>/`
- [ ] Imported into `Content/Funbox/Models/<name>/`
- [ ] Has collision (walk into it to check)
- [ ] Size looks right next to the character
- [ ] Sits on the ground properly
- [ ] Saved and committed
