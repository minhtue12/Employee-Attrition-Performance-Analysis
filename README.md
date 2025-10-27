# 📊 HR Analytics Dashboard — Employee Attrition & Performance Analysis
*Dự án Phân tích Dữ liệu Nhân sự (Power BI Project)*

---

## 🎯 1️⃣ Mục tiêu Dự án | Project Objective

Phân tích dữ liệu nhân sự để:
- Hiểu nguyên nhân nghỉ việc (Attrition)
- Đánh giá hiệu suất làm việc (Performance)
- Đưa ra chiến lược **giữ chân nhân viên (Retention Strategy)**

---

## 📁 2️⃣ Dữ liệu | Dataset Overview

**Nguồn:** HR Analytics Dataset (Kaggle)  
**Số lượng nhân viên:** 1,470  
**Số nghỉ việc:** 237  
**Tỷ lệ nghỉ việc:** 16.12%  
**Điểm hiệu suất trung bình:** 315.37%  
**Thu nhập trung bình:** 6.50K  

**Trường dữ liệu chính:**  
`EmployeeID, Age, Gender, Department, JobRole, EducationField, YearsAtCompany, MonthlyIncome, PerformanceRating, Attrition`

---

## 📊 3️⃣ Tổng Quan Dashboard | Dashboard Overview

### 🧭 Trang 1: Attrition Overview
**Chỉ số chính:**
- Total Employees: **1,470**
- Total Attrition: **237**
- Attrition Rate: **16.12%**
- Avg Performance: **315.37%**
- Avg Income: **6.5K**

**Tỷ lệ nghỉ việc theo phòng ban:**
| Department | Attrition Rate | Attrition Count | Insight |
|-------------|----------------|----------------|----------|
| Sales | **20.63%** | 92 | Cao nhất, áp lực doanh số |
| Human Resources | 19.05% | 12 | Số lượng ít nhưng tỷ lệ cao |
| R&D | 13.84% | 133 | Ổn định hơn nhưng số lượng lớn |

**Theo giới tính:**  
- Nam: 63.29% nghỉ việc  
- Nữ: 36.71%  
👉 Nam giới có xu hướng nghỉ việc **gấp đôi** nữ giới.  

**Theo độ tuổi:**  
- Dưới 30: **27.91%** (rủi ro cao nhất)  
- 30–40: 13.84%  
- 41–50: 10.56% (ổn định nhất)  
- >50: 12.59%  

**Theo thâm niên (YearsAtCompany):**  
- Năm đầu: **36.36%** nghỉ việc → **mất người nghiêm trọng**  
- Năm 13–14: 50% → **mid-career crisis**  
- 5–12 năm: ổn định (10–17%)  

---

### 📈 Trang 2: Performance Analysis

**Hiệu suất theo phòng ban:**
| Department | Avg Performance |
|-------------|----------------|
| R&D | **316.23%** |
| HR | 314.29% |
| Sales | 313.68% |
📊 → Hiệu suất khá đồng đều (chênh lệch chỉ 2.5%).  

**Thu nhập theo vị trí (Top 3):**
| Job Role | Monthly Income |
|-----------|----------------|
| Manager | 17K |
| Research Director | 16K |
| Healthcare Rep | 8K |

**Nhóm thu nhập thấp:**
| Job Role | Monthly Income |
|-----------|----------------|
| Lab Technician | 3K |
| Sales Rep | 3K |
| HR | 4K |

📉 Chênh lệch thu nhập: **x5.6 lần** giữa cao nhất & thấp nhất.  

**Attrition của High Performers:**  
- Tỷ lệ nghỉ việc của nhóm high performer: **16%**, bằng trung bình → **tổ chức chưa giữ chân người giỏi**.  

---

### 📊 Trang 3: Performance vs Attrition (Scatter Analysis)

- Biểu đồ **Bubble Chart** thể hiện mối quan hệ giữa:
  - **Thu nhập (MonthlyIncome)**
  - **Đánh giá hiệu suất (PerformanceRating)**
  - **Attrition (Có/Nghỉ việc)**

📌 Insight: Nhân viên có thu nhập thấp & điểm performance trung bình có xu hướng nghỉ việc cao hơn.  

---

## 💡 4️⃣ Insight & Recommendation

### 🔴 Critical Issues (Cần xử lý ngay)
1. **Năm đầu tiên:** Attrition 36.36% → cần cải thiện onboarding & mentoring.  
2. **Phòng Sales:** Attrition 20.63% → áp lực cao, cần điều chỉnh target & thưởng.  
3. **Nhân viên trẻ (<30):** 27.91% → cần career development rõ ràng.  
4. **High performers nghỉ nhiều (16%)** → thiếu retention policy riêng.  

### 🟡 Issues to Monitor  
- **Mid-career (13–14 năm):** burnout, thiếu cơ hội thăng tiến.  
- **Nam giới:** nghỉ việc nhiều hơn nữ → cần phân tích thêm.  

### 🟢 Strengths  
- Hiệu suất các phòng ban đồng đều.  
- Nhóm 41–50 tuổi ổn định cao.  
- Nhân viên có thâm niên 15–25 năm gắn bó tốt.  

---

## 🚀 5️⃣ Recommended Actions

| Ưu tiên | Giải pháp chính | Hành động cụ thể |
|----------|----------------|------------------|
| 1️⃣ | Giảm attrition năm đầu tiên | Onboarding, Buddy Program, Check-in meetings |
| 2️⃣ | Giữ chân Sales | Review compensation, giảm target, recognition |
| 3️⃣ | Retention cho High Performer | Fast-track promotion, learning program |
| 4️⃣ | Giữ nhân viên trẻ | Career path rõ ràng, modern culture |
| 5️⃣ | Mid-career support | Leadership program, internal mobility |

---

## 📉 6️⃣ Metrics Theo Dõi

**Hàng tháng:**  
- Attrition tổng & theo phòng ban  
- Attrition nhóm 0–12 tháng  
- Attrition high performer  

**Hàng quý:**  
- Exit interview insight  
- Satisfaction score  
- Promotion & mobility rate  

**Hàng năm:**  
- Cost of attrition  
- ROI retention program  
- Benchmark với ngành  

---

## 🧠 7️⃣ Kết luận | Conclusion

> Với **tỷ lệ nghỉ việc 16.12%**, tổ chức đang đối mặt với rủi ro nhân sự nghiêm trọng, đặc biệt là ở **năm đầu tiên (36%)** và **nhóm high performers**.  
>  
> Cần triển khai ngay chiến lược **onboarding, retention và career growth** để giữ chân nhân viên tiềm năng, đảm bảo hiệu suất và ổn định lâu dài.

---

## ⚙️ 8️⃣ Công cụ & Kỹ năng | Tools & Skills

- **Power BI** → Data Modeling,Data Cleaning, Data Transformation,DAX, KPI, Interactive Dashboard  
- **Analytical Skills** → Trend Analysis, Root Cause, HR Metrics  
- **Storytelling & Visualization** → Insight presentation  

---
