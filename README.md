from pathlib import Path

content = """# Contribution 1: Add `preferred_pickup_distance_from_top` Attribute to Resources

**Contribution Number:** 1  
**Student:** Hede Yang  
**Issue:** https://github.com/PyLabRobot/pylabrobot/issues/719  
**Status:** Phase I — In Progress

---

## Why I Chose This Issue

I chose this issue because it is a focused feature request that is small enough for a first open-source contribution while still requiring me to understand how a real Python codebase is structured. PyLabRobot represents laboratory equipment and other objects as reusable `Resource` instances. This issue asks for a resource-level default that can later be used to make robotic arm movements more consistent and easier to configure.

This task matches my current learning goals because it involves object-oriented Python, API design, serialization, backward compatibility, and unit testing. I hope to learn how to trace a feature through an existing codebase, make the smallest appropriate change, and submit a well-tested pull request.

---

## Understanding the Issue

### Problem Description

The base `Resource` class currently supports a `preferred_pickup_location`, which can store a full coordinate for where a robotic gripper should pick up a resource. However, resources do not currently have a `preferred_pickup_distance_from_top` attribute.

The missing attribute makes it harder to define a simple resource-specific default for robotic arm pickup movements. Different resources may need to be gripped at different vertical distances below their top surfaces. Without a dedicated attribute, downstream robotic arm logic cannot easily use a smart default on a resource-by-resource basis.

### Expected Behavior

A `Resource` should optionally store a `preferred_pickup_distance_from_top` value. The value should be available on the resource instance and should remain available after the resource is serialized and deserialized.

A likely interface is:

```python
resource = Resource(
  name="example",
  size_x=10,
  size_y=10,
  size_z=10,
  preferred_pickup_distance_from_top=2.5,
)

assert resource.preferred_pickup_distance_from_top == 2.5
