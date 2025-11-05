# 🧪 Intel GPU Mini Validation Case Study

## 📘 Overview

This project simulates a **GPU driver validation workflow**, similar to what an Intel GPU Software Validation Intern would perform.  
The goal is to analyze GPU driver updates, identify regressions, and report performance and stability issues.

The workflow includes:  
- Designing test scenarios  
- Comparing expected vs. observed outcomes  
- Identifying regressions  
- Summarizing results in a concise report

---

## 🎯 Objective

- Validate GPU driver performance across 50 simulated test scenarios.  
- Identify **regressions** in rendering, memory, video playback, temperature, and shader compilation.  
- Provide **structured analysis and visualizations** to demonstrate validation thinking.

---

## 🧩 Test Plan Overview

| Test_ID | Test_Name | Description |
|---------|-----------|-------------|
| T01     | Rendering Test | Verify that 3D objects and textures render correctly without distortion or missing assets. |
| T02     | Memory Stress Test | Push GPU memory usage to near maximum to test stability and memory leaks. |
| T03     | Video Playback Test | Test 4K/60fps video playback smoothness and frame synchronization. |
| T04     | Temperature Stability Test | Run extended GPU workloads to monitor thermal behavior. |
| T05     | Shader Compilation Test | Ensure all shaders compile and execute correctly. |
| ...     | ...             | ... (total 50 tests) |

---

## 📋 Expected Outcomes

| Test Name | Expected Outcome |
|-----------|-----------------|
| Rendering Test | All objects and textures render perfectly, no visual artifacts. |
| Memory Stress Test | Stable operation; no crashes or memory leaks. |
| Video Playback Test | Smooth playback at 60fps; no frame drops. |
| Temperature Stability Test | Temperature remains below 85°C. |
| Shader Compilation Test | All shaders compile within 2 seconds; no errors. |

---

## 🧠 Observed Results (Sample)

| Test_ID | Test_Name | Observed Outcome | Result |
|---------|-----------|-----------------|--------|
| T01 | Rendering Test | Texture_02 slightly blurry | ⚠️ Partial Pass |
| T02 | Memory Stress Test | Stable performance | ✅ Pass |
| T03 | Video Playback Test | Smooth playback | ✅ Pass |
| T04 | Temperature Stability Test | Peak 88°C | ⚠️ Warning |
| T05 | Shader Compilation Test | Compiled in 1.8s | ✅ Pass |

> **Note:** The full dataset includes **50 test entries** with simulated outcomes.

---

## 📊 Result Summary

| Result Type | Count |
|------------|-------|
| ✅ Pass | 35 |
| ⚠️ Partial Pass / Warning | 12 |
| ❌ Fail | 3 |

- **Pass:** Meets expected outcome  
- **Partial Pass / Warning:** Minor regressions detected  
- **Fail:** Significant performance drop or error  

---

## 🧾 Validation Report

> The **Intel GPU Driver (v1.4.2)** was tested using 50 validation scenarios. All tests executed successfully except for minor regressions in rendering and thermal performance. `Texture_02` appeared slightly blurry, indicating a possible rendering regression. The temperature peaked at 88°C during stress testing, slightly above the safe operational limit. Overall system stability remained intact with no crashes or shader compilation errors.  

---

## 📉 Data Interpretation

- **Rendering Regression:** Slight texture blur indicates a potential issue with **texture loading or mipmap levels**.  
- **Thermal Behavior:** Peak temperature above threshold suggests need for **fan curve or power optimization**.  
- **System Stability:** Memory, shader, and video tests passed, confirming stable GPU-driver interaction.  

**Insights:**  
- Out of 50 tests, **~15% showed minor regressions**.  
- Most tests remain stable, indicating **robust driver performance**.  
- Regression detection highlights areas for future driver optimization.

---

## 📊 Visualizations

The Python script generates a **pie chart** showing result distribution:

```python
import pandas as pd
import matplotlib.pyplot as plt

# Load Excel file
df = pd.read_excel("gpu_validation_checklist_50.xlsx")

# Summarize results
summary = df['Result'].value_counts()

# Plot pie chart
plt.figure(figsize=(6,6))
colors = ['green', 'orange', 'red']
plt.pie(summary, labels=summary.index, autopct='%1.1f%%', startangle=90, colors=colors)
plt.title("GPU Validation Test Results Distribution")
plt.show()
 ```
---

## 🧰 Tools & Technologies
- Python 3.x

- pandas — data handling

- matplotlib — visualization

- Excel (.xlsx) — dataset storage
  
  ----

  
  
