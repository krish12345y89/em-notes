**Bhai! Bilkul clear formatting mein deta hoon, download karne layak. Ye lo poori unit ka refined notes:**

---

## 📘 **UNIT: FORCE SYSTEMS – COMPLETE NOTES**

---

### **1. FORCE – BASICS**
- **Definition:** Push or pull causing motion, rotation, or deformation.
- **Vector Quantity:** Magnitude + Direction.
- **Effects:**  
  (i) Translation  
  (ii) Rotation  
  (iii) Deformation

---

### **2. PARTICLE EQUILIBRIUM**

**Particle:** Size negligible, only mass.  
**Condition:** All forces concurrent at particle.

**2D Particle Equilibrium:**
\[
\sum F_x = 0, \quad \sum F_y = 0
\]
*(2 equations → solve 2 unknowns)*

**3D Particle Equilibrium:**
\[
\sum F_x = 0, \quad \sum F_y = 0, \quad \sum F_z = 0
\]
*(3 equations → solve 3 unknowns)*

**3D Force Resolution Trick:**
If force \( F \) acts from \( A(x_1,y_1,z_1) \) to \( B(x_2,y_2,z_2) \):
\[
\vec{AB} = (x_2-x_1)\hat{i} + (y_2-y_1)\hat{j} + (z_2-z_1)\hat{k}
\]
\[
L = \sqrt{(x_2-x_1)^2 + (y_2-y_1)^2 + (z_2-z_1)^2}
\]
\[
F_x = F \cdot \frac{x_2-x_1}{L}, \quad F_y = F \cdot \frac{y_2-y_1}{L}, \quad F_z = F \cdot \frac{z_2-z_1}{L}
\]

---

### **3. RIGID BODY EQUILIBRIUM**

**Rigid Body:** Size matters → forces non-concurrent.

**2D Rigid Body Equilibrium:**
\[
\sum F_x = 0, \quad \sum F_y = 0, \quad \sum M_O = 0
\]
*(3 equations → solve 3 unknowns)*

**3D Rigid Body Equilibrium:**
\[
\sum F_x = 0, \ \sum F_y = 0, \ \sum F_z = 0, \ \sum M_x = 0, \ \sum M_y = 0, \ \sum M_z = 0
\]
*(6 equations → solve 6 unknowns)*

---

### **4. MOMENT OF FORCE**

**Scalar Form (2D):**
\[
M_O = F \times d_{\perp}
\]
\( d_{\perp} \) = perpendicular distance from point O to force line.

**Vector Form (3D):**
\[
\vec{M}_O = \vec{r} \times \vec{F}
\]
\( \vec{r} \) = position vector from O to any point on force line.

**Varignon’s Theorem:**
\[
M_O(\vec{F}) = M_O(F_x) + M_O(F_y) + M_O(F_z)
\]
*Moment of force = Sum of moments of its components.*

---

### **5. COUPLE**

**Properties:**
1. Resultant force = zero.
2. Moment is constant (independent of point).
3. Can be moved anywhere in body.
4. Magnitude = \( F \times d \) (force × perpendicular distance).

**Couple Moment Vector:**
\[
\vec{M} = \vec{r} \times \vec{F}
\]
\( \vec{r} \) = vector from any point on one force to any point on other force.

---

### **6. FREE BODY DIAGRAM (FBD) – STEP BY STEP**

1. **Identify body** to analyze.
2. **Isolate it** from surroundings.
3. **Draw outline**.
4. **Show ALL external forces**:
   - Applied loads
   - Self-weight (at centroid, ↓)
   - Support reactions
5. **Label everything**.

**Common Supports & Reactions:**

| Support          | 2D Reactions            | 3D Reactions                     |
|------------------|-------------------------|----------------------------------|
| Roller           | 1 (⊥ to surface)        | -                                |
| Smooth Surface   | 1 (Normal)              | -                                |
| Cable            | 1 (Tension along cable) | -                                |
| Hinge/Pin        | 2 (R_x, R_y)            | 3 (R_x, R_y, R_z)                |
| Fixed Support    | 3 (R_x, R_y, M)         | 6 (3 forces + 3 moments)         |
| Ball & Socket    | -                       | 3 (R_x, R_y, R_z)                |
| Journal Bearing  | -                       | 2 (R_x, R_z)                     |

---

### **7. EQUATIONS OF EQUILIBRIUM – SHORTCUTS**

**For 2D Systems:**

| Case                     | Equations to Use                     |
|--------------------------|--------------------------------------|
| General Loading          | ΣFx=0, ΣFy=0, ΣM_A=0                 |
| Concurrent Forces        | ΣFx=0, ΣFy=0                         |
| Parallel Forces          | ΣFy=0, ΣM_A=0, ΣM_B=0                |

**Alternative Equation Sets (if stable):**
1. ΣFx=0, ΣM_A=0, ΣM_B=0  *(AB not ⟂ to x-axis)*
2. ΣM_A=0, ΣM_B=0, ΣM_C=0  *(A,B,C non-collinear)*

---

### **8. RESULTANT OF FORCE SYSTEM**

**2D System:**
1. \( R_x = \sum F_x \), \( R_y = \sum F_y \)
2. \( R = \sqrt{R_x^2 + R_y^2} \), \( \theta = \tan^{-1}(R_y / R_x) \)
3. Find \( M_O = \sum M_O \) about point O.
4. Position of resultant: \( d = |M_O| / R \) from O.

**3D System:**
1. \( \vec{R} = \sum \vec{F} \)
2. \( \vec{M}_O = \sum (\vec{r} \times \vec{F}) + \sum \vec{C} \)
3. Can be reduced to wrench (force + parallel couple).

---

### **9. MUST-KNOW FORMULAS**

1. **2D Resultant:**
\[
R = \sqrt{(\sum F_x)^2 + (\sum F_y)^2}, \quad \theta = \tan^{-1}\left(\frac{\sum F_y}{\sum F_x}\right)
\]

2. **Moment in 2D (using coordinates):**
\[
M_O = F_x \cdot y - F_y \cdot x
\]
*(x,y = coordinates of force point w.r.t O)*

3. **Direction Cosines:**
\[
l = \frac{x_2-x_1}{L}, \ m = \frac{y_2-y_1}{L}, \ n = \frac{z_2-z_1}{L}
\]
\[
l^2 + m^2 + n^2 = 1
\]

4. **Position Vector Cross Product:**
\[
\vec{M} = 
\begin{vmatrix}
\hat{i} & \hat{j} & \hat{k} \\
r_x & r_y & r_z \\
F_x & F_y & F_z
\end{vmatrix}
\]

---

### **10. EXAM NUMERICAL PATTERNS**

**Type 1: Beam with Supports**
- Draw FBD
- Use ΣM_A=0 to find one reaction
- Use ΣFy=0 to find other

**Type 2: Frames/Machines**
- Disassemble members
- Draw FBD of each member
- Apply equilibrium to pins/joints

**Type 3: 3D Table/Stand**
- Use ΣFz=0
- Use ΣM_x=0, ΣM_y=0 wisely
- Solve 3 equations

---

### **11. EXAM TIPS**

✅ **Always draw FBD first – 50% marks fixed**  
✅ **Label forces clearly with arrows**  
✅ **Choose moment point where max unknowns intersect**  
✅ **Check units (kN vs N)**  
✅ **Verify by back-substitution**  
✅ **In 3D, use direction cosines method**  
✅ **Stick to one sign convention**

---

**Bhai, ye notes print kar lo aur last moment revision mein kaam aayenge. Har topic ke saath 1-2 numerical practice zaroor kar lena. All the best! 🚀**

*(Need more numericals? Specific topic? Just ask!)*
