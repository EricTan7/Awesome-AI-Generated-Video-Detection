# Detailed anomaly taxonomy

[Back to detection strategies](../README.md#detection-strategies).

The anomaly taxonomy describes observable evidence; the detection taxonomy describes how that evidence is operationalized. Similar anomalies can arise from different generator families or subsequent processing. None of the examples below is, by itself, proof of AI generation.

The tables follow the revised manuscript.

### Statistical Signal Anomalies

| Subdimension | Observable anomaly | Description |
| --- | --- | --- |
| Structural and Periodic Pattern Anomalies | High-Frequency Noise | Unnatural pixel-level or spectral components associated with synthesis, reconstruction, decoding, or subsequent processing. |
| Structural and Periodic Pattern Anomalies | Grid/Checkerboard | Regular spatial structures or periodic spectral peaks associated with learned upsampling or decoder operations. |
| Structural and Periodic Pattern Anomalies | Ringing/Haloing | Unnatural halos or ghosting at contours, creating artificial foreground-background separation. |
| Visual Fidelity Anomalies | Over-smoothing | Loss of micro-textures (pores, fabric), resulting in a smeared, plastic, or waxy appearance. |
| Visual Fidelity Anomalies | Edge Blurring | Indistinct interfaces causing objects to appear artificially “pasted” onto the background. |
| Visual Fidelity Anomalies | Localized Blurring | Abnormal regional blur inconsistent with the surrounding image. |
| Chromatic Anomalies | Color Banding | Non-smooth transitions, obvious blocking boundaries, or color bleeding across semantic regions. |
| Chromatic Anomalies | Oversaturation | Unusually intense or clipped colors inconsistent with the surrounding appearance. |
| Temporal Signal Inconsistency Anomalies | Texture Boiling | Temporal instability on stationary surfaces where pixels drift or flicker like boiling water. |
| Temporal Signal Inconsistency Anomalies | Flickering/Jitter | Drastic fluctuations in global illumination or high-frequency oscillation of object contours. |
| Temporal Signal Inconsistency Anomalies | Frame Drops | Discontinuous temporal sequences characterized by sudden interruptions or motion jumps. |

### Physical Consistency Violations

| Subdimension | Observable anomaly | Description |
| --- | --- | --- |
| Dynamics and Kinetics Violations | Rigidity Violation | Rigid bodies exhibiting fluid properties, spontaneous transformations, or gelatin-like distortions. |
| Dynamics and Kinetics Violations | Gravity Failure | Motion violating gravity, such as entities hovering or fluids failing to flow downwards. |
| Dynamics and Kinetics Violations | Clipping/Collision Failure | Unnatural interpenetration of objects or limbs passing through solid barriers without collision. |
| Dynamics and Kinetics Violations | Material Dynamics Mismatch | Motion failing to conform to inertia, fluid dynamics, or expected material properties. |
| Geometry and Spatial Logic Violations | Perspective Distortion | Chaotic geometry where lines fail to converge or background architectures distort across frames. |
| Geometry and Spatial Logic Violations | Scale Mismatch | Inconsistent object scale that conflicts with scene geometry. |
| Geometry and Spatial Logic Violations | Occlusion Relationship Error | Confused depth relationships where background objects appear in front of the foreground. |
| Optical and Lighting Consistency Violations | Shadow Logic Errors | Inconsistent light source directionality or absence of shadows under strong illumination. |
| Optical and Lighting Consistency Violations | Mirror Dissociation | Reflection inconsistencies in specular surfaces that violate geometric optics laws. |
| Optical and Lighting Consistency Violations | Temporal Lighting Inconsistency | Illumination evolution contradicting logic, such as random flickering with static light sources. |

### Semantic and Logical Discrepancies

| Subdimension | Observable anomaly | Description |
| --- | --- | --- |
| Biological and Structural Integrity Anomalies | Anatomical Inconsistency | Biological malformations including polydactyly (six fingers), inverted joints, or misplaced features. |
| Biological and Structural Integrity Anomalies | Object Deformity | Illogical duplication, absence, or chaotic arrangement of components (e.g., extra chair legs). |
| Biological and Structural Integrity Anomalies | Illegible Text | Textual elements rendered as nonsensical pseudo-glyphs or unreadable blurry strokes. |
| Identity and Object Consistency Anomalies | Identity / Class Drift | Subjects spontaneously morphing into different entities or classes during playback. |
| Identity and Object Consistency Anomalies | Object Permanence Failure | Entities disappearing after brief occlusion or manifesting without proper context. |
| Causal Logic and Interaction Anomalies | Interaction Failure | Causal failures in physical contact, such as doors opening prior to contact or interaction. |
| Causal Logic and Interaction Anomalies | Aimless Action | Actions lacking intent or context, including repetitive motions or incongruent expressions. |
| Cross-Modal Consistency Anomalies | Visual–Textual Misalignment | Video content or temporal evolution that conflicts with the associated textual condition or semantic description. |
| Cross-Modal Consistency Anomalies | Audio–Visual Inconsistency | Temporal or semantic disagreement between visible events and the accompanying audio. |
