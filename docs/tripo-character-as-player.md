# Make your Tripo character the player (Unreal Engine 5.8)

Goal: you press **Play**, and instead of the grey mannequin, **your Tripo character** runs, jumps, and works with a controller.

This guide assumes:

- You made a project from the **Third Person** template (for example `ChoppersFun`), and pressing Play already works.
- You have a character from Tripo, rigged as a humanoid.

Time: about 30 to 45 minutes the first time.

> **Names can differ a little.** Epic tweaks the template and menus between versions. If a name in this guide doesn't match exactly, use the **search box** in the Content Browser or the Details panel. The step will be the same idea.

---

## The big idea (read this once)

Animations in Unreal are tied to a **skeleton**. The template's running and jumping animations are made for the mannequin's skeleton, and your Tripo character has its own, different skeleton.

To make them work together, Unreal uses an **IK Retargeter**. It's a "translator" that copies motion from one skeleton onto another.

In this guide we use the easiest and most reliable trick for beginners:

1. Keep the mannequin in the character, but make it **invisible**. It keeps doing all the running and jumping like before.
2. Attach your Tripo character to it, and have it **copy the mannequin's pose every frame** through the IK Retargeter.

The upside: every animation, jump and control from the template keeps working, and you don't have to rebuild any animation logic.

---

## Part 1: Rig and export from Tripo

1. Open your base-body model in Tripo and choose **Rig** (auto-rig).
2. Pick the **humanoid / biped** rig type.
3. Preview one of Tripo's test animations. Check that the arms, legs and head bend in the right places.
4. **Export** as **FBX** with the skeleton included. If Tripo offers a skeleton style or "game engine" preset, pick the one that mentions **Unreal**. If there isn't one, the default is fine.
5. Save the file to the repo at:

   ```
   SourceModels/Tripo/<character_name>/<character_name>_rigged.fbx
   ```

> **Tip:** A T-pose or A-pose model (arms out to the sides) rigs much better than a model with its arms down. Your turnaround sheets are already in T-pose, so you're set.

---

## Part 2: Import into Unreal

1. In the **Content Browser**, make a folder: `Content/Funbox/Characters/<character_name>/`.
2. Drag the `.fbx` file into that folder.
3. In the import window:
   - Make sure it's importing as a **Skeletal Mesh**, not a Static Mesh.
   - **Skeleton**: leave it **empty**, so Unreal makes a new skeleton for your character. Don't pick the mannequin skeleton.
   - **Import Animations**: on, if you exported any Tripo animations. Otherwise it doesn't matter.
   - Click **Import**.

You'll get a **Skeletal Mesh**, a **Skeleton**, a **Physics Asset**, plus materials and textures.

Double-click the **Skeletal Mesh** to check it. You should see your character, and the **Skeleton Tree** panel should list bones like `pelvis` / `hips`, `spine`, `head`, `upperarm`, `thigh` and so on.

---

## Part 3: Make the IK Retargeter (the "translator")

Unreal can build this for you automatically.

1. In the Content Browser, go to the template's mannequin animations. They're usually somewhere like `Content/Characters/Mannequins/Anims/`. You can also search for **MM_Idle**.
2. **Right-click** an idle animation (for example `MM_Idle`) and choose **Retarget Animation Assets**.
3. In the window that opens:
   - **Target Preview Mesh** (or **Target Skeletal Mesh**): pick **your Tripo character**.
   - Watch the preview. Your character should copy the mannequin's idle pose.
   - In the **Details** side panel, make sure **Auto Generate Retargeter** is ticked, and also tick **Export Retarget Assets**.
4. Tick the checkbox next to the idle animation in the list, then click **Export Animations**.
5. Choose your character's folder (`Content/Funbox/Characters/<character_name>/`) and click **Export**.

You now have an **IK Retargeter** asset (named something like `RTG_...`), two **IK Rig** assets, and a retargeted idle animation.

### If the preview looks wrong

- **Arms are bent weird or twisted**: double-click the **IK Retargeter**. Switch the mode at the top to **Edit Retarget Pose**, then right-click and choose **Auto Align → Align All Bones**. Click **Save**.
- **Some body parts don't move at all**: double-click **your character's IK Rig** (not the mannequin's) and click **Auto Retarget Chains** in the toolbar. Save, then check the retargeter again.

---

## Part 4: Make an Animation Blueprint that copies the mannequin

1. In your character's folder, right-click your **Skeletal Mesh** and choose **Create → Anim Blueprint**. Name it `ABP_<character_name>`.
2. Double-click it to open it, and open the **AnimGraph** tab.
3. Right-click on empty space, search for **Retarget Pose From Mesh**, and add it.
4. Connect its output pin to the **Output Pose** node.
5. Click the **Retarget Pose From Mesh** node. In the **Details** panel:
   - **IK Retargeter Asset**: pick the `RTG_...` asset from Part 3.
   - Make sure **Use Attached Parent** is ticked. This means "copy the pose from the mesh I'm attached to", which will be the invisible mannequin.
6. Click **Compile**, then **Save**.

---

## Part 5: Put your character in the player Blueprint

1. Open the player character Blueprint. In the Third Person template it's usually `Content/ThirdPerson/Blueprints/BP_ThirdPersonCharacter`. You can also search for **BP_ThirdPersonCharacter**.
2. In the **Components** panel (top left), click **Mesh**. That's the mannequin.

### 5a. Hide the mannequin, but keep it animating

With **Mesh** selected, in the **Details** panel:

- Search for **Visible** and **untick** it.
- Search for **Visibility Based Anim Tick Option** and set it to **Always Tick Pose and Refresh Bones**. This is important, because otherwise an invisible mesh stops animating and your character freezes.

### 5b. Add your character

1. With **Mesh** still selected, click **+ Add** → **Skeletal Mesh** (it may be called **Skeletal Mesh Component**). Name it `TripoBody`.
2. Make sure `TripoBody` sits **under** `Mesh` in the component list, as a child. If it doesn't, drag it onto `Mesh`.
3. With `TripoBody` selected, in the **Details** panel:
   - **Skeletal Mesh Asset**: your Tripo character.
   - **Animation Mode**: **Use Animation Blueprint**.
   - **Anim Class**: `ABP_<character_name>`.
   - **Location** and **Rotation**: set everything to **0** for now.
4. Click **Compile**, then **Save**.

### 5c. Play!

Press **Play**. Your Tripo character should now run, jump and look around, exactly like the mannequin did. 🎉

**Controller support:** The Third Person template already supports gamepads. Plug in an Xbox or PlayStation controller before pressing Play: the left stick moves, the right stick turns the camera, and the bottom face button jumps.

---

## Common fixes

### My character is tiny or huge

The mannequin is about **180 cm** tall and the capsule (the invisible pill around the player) is sized for that.

- **Quick fix**: select `TripoBody` in the Blueprint and change its **Scale** (for example 1.2 for bigger). Do this only if the animation still looks right.
- **Proper fix**: open the Tripo **Skeletal Mesh**, find **Import Uniform Scale** (in the Asset Details, under import settings), change it (for example `100` if it imported in meters and is tiny), then click **Reimport**. After that, redo the preview in Part 3 to make sure it still matches.

If your character is much shorter or wider than the mannequin, you can also adjust the capsule. Click **CapsuleComponent** in the Blueprint and change **Capsule Half Height** and **Capsule Radius**.

### My character is facing sideways or backwards

Unreal characters face the **red X arrow** in the Blueprint viewport.

- Select `TripoBody` and change **Rotation Z** (yaw) to **90**, **-90** or **180** until your character faces the same way as the red arrow.
- Compile and test. The face should look where you run.

### My character's feet float above the floor, or sink into it

1. **Easiest**: select `TripoBody` and change **Location Z** up or down a little (for example -5 or +10) until the feet touch the ground in the viewport.
2. **If it's still off while running**: open the **IK Retargeter**. In the stack of operations on the left, open **Run IK Rig** and turn on **Floor Constraint**. Then check **Pelvis Motion**, which controls how high the hips sit. Save and test again.
3. **If it floats only in some animations**: in the IK Retargeter, under **Root Motion**, set **Root Height Source** to **Snap To Ground**.

### My character is frozen in a T-pose

- Check that **Visibility Based Anim Tick Option** on the hidden **Mesh** is set to **Always Tick Pose and Refresh Bones** (step 5a).
- Check that `TripoBody` is a **child of Mesh** (step 5b).
- Check that `ABP_<character_name>` has the **IK Retargeter Asset** set and is compiled (Part 4).

### Arms go through the body, or the big hat clips into the head

That's normal with cartoon proportions. Open the **IK Retargeter**, go to **Edit Retarget Pose**, select the upper arm bones of **your** character, and rotate them slightly outward. Save and test. Small changes go a long way.

### I see two characters

The mannequin is still visible. Untick **Visible** on **Mesh** (step 5a).

---

## Save your work

- In Unreal: **File → Save All** (Ctrl+Shift+S).
- In GitHub Desktop: commit with a message like "Make Tripo character the player", then push.

### Checklist

- [ ] Rigged in Tripo as a humanoid and exported FBX with the skeleton
- [ ] Imported as a Skeletal Mesh with its own new skeleton
- [ ] IK Retargeter made, and the preview copies the mannequin
- [ ] `ABP_<character_name>` uses **Retarget Pose From Mesh** with that retargeter
- [ ] Mannequin hidden but still ticking; `TripoBody` added under it
- [ ] Facing the right way, right size, feet on the floor
- [ ] Works with a controller
- [ ] Saved and committed
