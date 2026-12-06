# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 


### **PROCEDURE**

1. **Start New Design:** Open **Autodesk Fusion 360** and open a new design file (`Ctrl + N`).
2. **Set Units:** Verify that the document units are set to **Millimeters (mm)** under *Document Settings*.
3. **Create Sketch:** Click **Create Sketch** and select the **XY Plane**.
4. **Draw Central Hub:** Draw the outer central circle of diameter **$\varnothing$66 mm** and an inner construction circle of diameter **$\varnothing$40 mm** at the origin `(0, 0)`.
5. **Create Internal Splines:** Draw a circle/arc of radius **R6 mm** on the $\varnothing$40 mm construction circle, apply **Circular Pattern** with a quantity of **6**, and trim the overlapping inner segments.
6. **Draw Bottom Mounting Arm:** Locate a center point **50 mm** (`24 + 26 mm`) vertically below the origin and draw two concentric circles of diameter **$\varnothing$10 mm** and **$\varnothing$20 mm**.
7. **Draw Left & Right Arms:** Locate center points at **47 mm** left and right from the vertical axis and **26 mm** below the horizontal axis; draw concentric circles of **R7 mm** and **R10 mm** at both centers.
8. **Connect with Tangent Arcs:** Use **Tangent Arc** (or **Circle** with **Tangent** constraints) to connect the central hub and the three outer arms using **R20 mm** upper/lower arcs and **R10 mm** inner fillets.
9. **Trim & Constrain:** Use the **Trim (`T`)** tool to remove unwanted construction lines and overlapping curves until a closed profile is formed.
10. **Verify & Finish Sketch:** Use the **Inspect > Measure** tool to verify all dimensions, then click **Finish Sketch**.
11. **Draft in ISO Standard:** Switch to the **Drawing Workspace** (*Design > Drawing > From Design*), select the **ISO** standard, place the base view, add centerlines and dimensions, and export the drawing.

## SKETCHS
![image](https://user-images.githubusercontent.com/113594316/198208087-87ed794e-5f1c-4583-82e0-f29699dfc305.png)

## OUTPUT
<img width="647" height="397" alt="image" src="https://github.com/user-attachments/assets/3946aa33-9a79-480f-8e9a-56c0fec9bac0" />


<img width="720" height="516" alt="image" src="https://github.com/user-attachments/assets/6cf6a13c-3db6-4c51-80ff-098ed9113f0d" />



## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
