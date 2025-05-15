# My Block diagram

```mermaid
---
config:
  layout: fixed
---
flowchart TD
    n1["Fish Image"] --> n5[" "]
    n5 -.- n6["Sam2<br>U2-Net"]
    n5 --> n2["Mask Image"]
    n7["Segment"] -.- n5
    n2 --> n8[" "]
    n9["Keypointing"] -.- n8
    n8 -.- n10["Yolo-pose<br>RTMPose"]
    n8 --> n12["KP ratios"]
    n12 --> n13[" "]
    n13 -.- n16["Random<br>Forest"]
    n13 --> n14["Class"]
    n15["Clustering or<br>Classifier"] -.- n13
    n11["Mask<br>DS"]
    n1@{ shape: rect}
    n5@{ shape: diam}
    n6@{ shape: text}
    n2@{ shape: rect}
    n7@{ shape: text}
    n8@{ shape: diam}
    n9@{ shape: text}
    n10@{ shape: text}
    n12@{ shape: doc}
    n13@{ shape: diam}
    n16@{ shape: text}
    n14@{ shape: doc}
    n15@{ shape: text}
    n11@{ shape: cyl}

```