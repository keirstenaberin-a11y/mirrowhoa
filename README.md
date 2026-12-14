"""
MIRROWHOA - 3D Concept Prototype Generator (Blender Python Script)
Project: Mindful, Invisible, Reflection and Routine Optimizer
         for Wellness, Health, Outfits and Ambient

Usage:
1. Open Blender (3.x or 4.x).
2. Switch to the 'Scripting' workspace tab.
3. Create a new text block (+ New), paste this script, and click 'Run Script'.
4. Switch back to 'Layout' and set viewport shading to 'Material Preview' or 'Rendered'.
"""

import math
import bpy


def clear_scene() -> None:
    """Remove all existing objects from the active Blender scene."""
    bpy.ops.object.select_all(action="SELECT")
    bpy.ops.object.delete(use_global=False)


def create_material(
    name: str,
    base_color: tuple[float, float, float, float],
    metallic: float = 0.0,
    roughness: float = 0.4,
    emission_strength: float = 0.0,
) -> bpy.types.Material:
    """Create a Principled BSDF material with optional emissive glow."""
    material = bpy.data.materials.new(name=name)
    material.use_nodes = True

    principled = material.node_tree.nodes.get("Principled BSDF")
    principled.inputs["Base Color"].default_value = base_color
    principled.inputs["Metallic"].default_value = metallic
    principled.inputs["Roughness"].default_value = roughness

    if emission_strength > 0.0:
        if "Emission Color" in principled.inputs:
            principled.inputs["Emission Color"].default_value = base_color
            principled.inputs["Emission Strength"].default_value = emission_strength
        elif "Emission" in principled.inputs:
            principled.inputs["Emission"].default_value = base_color
            principled.inputs["Emission Strength"].default_value = emission_strength

    return material


def build_materials() -> dict[str, bpy.types.Material]:
    """Build the core materials used in the MIRROWHOA concept prototype."""
    return {
        "frame": create_material(
            "Mirrowhoa_OffWhite_Frame", (0.94, 0.92, 0.89, 1.0), metallic=0.05, roughness=0.35
        ),
        "glass": create_material(
            "Mirrowhoa_Smart_Glass", (0.85, 0.90, 0.95, 1.0), metallic=0.95, roughness=0.04
        ),
        "led": create_material(
            "Mirrowhoa_TrueColor_LED", (1.00, 0.96, 0.88, 1.0), emission_strength=4.5
        ),
        "sensor": create_material(
            "Mirrowhoa_Dark_Sensor_Glass", (0.04, 0.04, 0.05, 1.0), metallic=0.20, roughness=0.10
        ),
        "accent": create_material(
            "Mirrowhoa_Champagne_Trim", (0.78, 0.68, 0.52, 1.0), metallic=0.80, roughness=0.25
        ),
    }


def create_mirror_panel(
    name: str,
    width: float,
    height: float,
    depth: float,
    location: tuple[float, float, float],
    materials: dict[str, bpy.types.Material],
    rot_z_deg: float = 0.0,
    is_center: bool = False,
) -> bpy.types.Object:
    """Create a tri-fold mirror panel with smart lighting and optional center modules."""
    parent = bpy.data.objects.new(name, None)
    bpy.context.collection.objects.link(parent)
    parent.location = location
    parent.rotation_euler = (0.0, 0.0, math.radians(rot_z_deg))

    # Outer frame
    bpy.ops.mesh.primitive_cube_add(size=1)
    frame = bpy.context.active_object
    frame.name = f"{name}_Frame"
    frame.scale = (width, depth, height)
    frame.location = (0.0, 0.0, height / 2.0)
    frame.data.materials.append(materials["frame"])
    frame.parent = parent

    # Reflective smart glass
    bpy.ops.mesh.primitive_cube_add(size=1)
    glass = bpy.context.active_object
    glass.name = f"{name}_Glass"
    glass.scale = (width * 0.82, depth * 0.40, height * 0.86)
    glass.location = (0.0, -depth * 0.35, height / 2.0)
    glass.data.materials.append(materials["glass"])
    glass.parent = parent

    # Adjustable true-color LED edge trim
    bpy.ops.mesh.primitive_cube_add(size=1)
    led = bpy.context.active_object
    led.name = f"{name}_LED_Trim"
    led.scale = (width * 0.85, depth * 0.20, height * 0.89)
    led.location = (0.0, -depth * 0.32, height / 2.0)
    led.data.materials.append(materials["led"])
    led.parent = parent

    if is_center:
        # Top ornamental crest
        bpy.ops.mesh.primitive_cylinder_add(vertices=32, radius=width * 0.32, depth=depth)
        crest = bpy.context.active_object
        crest.name = "Mirrowhoa_Top_Crest"
        crest.rotation_euler = (math.radians(90.0), 0.0, 0.0)
        crest.location = (0.0, 0.0, height)
        crest.data.materials.append(materials["frame"])
        crest.parent = parent

        # Privacy shutter and smart vision sensor housing
        bpy.ops.mesh.primitive_cube_add(size=1)
        shutter_housing = bpy.context.active_object
        shutter_housing.name = "Mirrowhoa_Privacy_Shutter_Housing"
        shutter_housing.scale = (width * 0.24, depth * 0.60, 0.06)
        shutter_housing.location = (0.0, -depth * 0.42, height * 0.88)
        shutter_housing.data.materials.append(materials["sensor"])
        shutter_housing.parent = parent

        # Smart vision lens
        bpy.ops.mesh.primitive_cylinder_add(vertices=24, radius=0.015, depth=0.02)
        lens = bpy.context.active_object
        lens.name = "Mirrowhoa_Smart_Vision_Lens"
        lens.rotation_euler = (math.radians(90.0), 0.0, 0.0)
        lens.location = (-0.03, -depth * 0.72, height * 0.88)
        lens.data.materials.append(materials["accent"])
        lens.parent = parent

        # Built-in bottom speaker bar
        bpy.ops.mesh.primitive_cube_add(size=1)
        speaker_bar = bpy.context.active_object
        speaker_bar.name = "Mirrowhoa_Speaker_Bar"
        speaker_bar.scale = (width * 0.45, depth * 0.50, 0.04)
        speaker_bar.location = (0.0, -depth * 0.40, height * 0.08)
        speaker_bar.data.materials.append(materials["accent"])
        speaker_bar.parent = parent

    return parent


def build_pocket_compact(materials: dict[str, bpy.types.Material]) -> None:
    """Create the on-the-go Pocket Compact companion positioned beside the mirror."""
    bpy.ops.mesh.primitive_cylinder_add(vertices=32, radius=0.065, depth=0.014)
    compact_base = bpy.context.active_object
    compact_base.name = "Mirrowhoa_Pocket_Compact_Base"
    compact_base.location = (0.85, -0.15, 0.75)
    compact_base.data.materials.append(materials["frame"])

    bpy.ops.mesh.primitive_cylinder_add(vertices=32, radius=0.065, depth=0.010)
    compact_lid = bpy.context.active_object
    compact_lid.name = "Mirrowhoa_Pocket_Compact_Lid"
    compact_lid.location = (0.85, -0.09, 0.81)
    compact_lid.rotation_euler = (math.radians(75.0), 0.0, 0.0)
    compact_lid.data.materials.append(materials["accent"])


def setup_stage() -> None:
    """Add a floor plane, area key light, and default camera."""
    bpy.ops.mesh.primitive_plane_add(size=6, location=(0.0, 0.0, 0.0))
    floor = bpy.context.active_object
    floor.name = "Stage_Floor"

    bpy.ops.object.light_add(type="AREA", location=(1.5, -2.2, 2.4))
    key_light = bpy.context.active_object
    key_light.name = "Stage_Key_Light"
    key_light.data.energy = 250.0
    key_light.data.size = 2.0

    bpy.ops.object.camera_add(
        location=(0.25, -2.7, 1.05),
        rotation=(math.radians(85.0), 0.0, math.radians(5.0)),
    )
    bpy.context.scene.camera = bpy.context.active_object


def main() -> None:
    clear_scene()
    materials = build_materials()

    center_w, side_w = 0.62, 0.36
    panel_h, panel_d = 1.65, 0.045

    create_mirror_panel(
        "Mirrowhoa_Center",
        center_w,
        panel_h,
        panel_d,
        (0.0, 0.0, 0.0),
        materials=materials,
        rot_z_deg=0.0,
        is_center=True,
    )
    create_mirror_panel(
        "Mirrowhoa_Left",
        side_w,
        panel_h * 0.93,
        panel_d,
        (-0.46, -0.09, 0.0),
        materials=materials,
        rot_z_deg=26.0,
    )
    create_mirror_panel(
        "Mirrowhoa_Right",
        side_w,
        panel_h * 0.93,
        panel_d,
        (0.46, -0.09, 0.0),
        materials=materials,
        rot_z_deg=-26.0,
    )

    build_pocket_compact(materials)
    setup_stage()


if __name__ == "__main__":
    main()
