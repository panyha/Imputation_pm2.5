# 🌫️ Thailand PM2.5 Data Preparation (2021–2024)

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

เตรียมข้อมูลฝุ่น PM2.5 รายวันจากสถานีตรวจวัด Air4Thai ทั่วประเทศไทย ตั้งแต่จัดรูปแบบวันที่ วิเคราะห์ข้อมูลสูญหาย คัดกรองสถานี เติมค่า ไปจนถึงวัดความแม่นยำของการเติม

> Data preparation for daily PM2.5 readings from Thailand's Air4Thai stations: date cleaning, missing-value analysis, station filtering, interpolation, and imputation accuracy testing.

## 📊 ผลลัพธ์โดยย่อ

| รายการ | ค่า |
|---|---|
| ช่วงเวลา | 1 ม.ค. 2021 – 31 ธ.ค. 2024 (1,461 วัน) |
| สถานีตั้งต้น | 98 |
| สถานีที่ใช้ | 76 (ตัด 22 สถานีที่ข้อมูลหายเกิน 30%) |
| ค่าที่เติม | 2.9% ของชุดข้อมูลสุดท้าย |

## 🔄 ขั้นตอนการทำงาน

```mermaid
flowchart LR
    A[โหลด CSV 4 ปี] --> B[แก้รูปแบบวันที่<br/>และวันที่ซ้ำ]
    B --> C[รวมเป็น<br/>time series]
    C --> D[วิเคราะห์<br/>ข้อมูลสูญหาย]
    D --> E[คัดกรองสถานี]
    E --> F[เติมค่า]
    F --> G[วัดความแม่นยำ]
    G --> H[บันทึกผล]
```

## 🔍 สิ่งที่พบในข้อมูล

- **รูปแบบวันที่ไม่ตรงกัน** ปี 2021–2023 เป็น `MM/DD/YYYY` แต่ปี 2024 เป็น `DD/MM/YYYY`
- **วันที่ซ้ำ** วันที่ 30 มิ.ย. 2021 มีสองแถว และไม่มีวันที่ 29 มิ.ย.
- **สถานีเริ่มเก็บข้อมูลไม่พร้อมกัน** จาก 78 สถานีในปี 2021 เป็น 96 สถานีในปี 2024

![แผนภาพข้อมูลสูญหาย สีเหลืองคือวันที่ไม่มีข้อมูล](images/missing_heatmap.png)

*สีเหลือง = ข้อมูลหาย, สีม่วง = มีข้อมูล*

## 🎯 ความแม่นยำของการเติมค่า

ทดสอบโดยซ่อนค่าจริงเป็นช่วงติดกัน เติมกลับ แล้วเทียบกับค่าจริง ตัวเลขคือ MAE (µg/m³) ยิ่งต่ำยิ่งดี

| หายติดกัน (วัน) | Interpolation (ที่ใช้) | Forward fill | Monthly mean |
|---:|---:|---:|---:|
| 1 | **3.15** | 4.52 | 7.20 |
| 7 | **5.97** | 7.62 | 7.91 |
| 30 | **7.21** | 8.98 | 7.35 |
| 90 | 9.24 | 12.72 | **8.17** |

Interpolation แม่นที่สุดเมื่อข้อมูลหายไม่เกินราว 30 วัน ถ้าหายนานกว่านั้น ค่าเฉลี่ยรายเดือนแม่นกว่า

![กราฟความคลาดเคลื่อนตามความยาวของช่วงที่หาย](images/imputation_error.png)

## 📁 โครงสร้างไฟล์

```text
.
├── README.md
├── pm25_data_preparation.ipynb   # โน้ตบุ๊กหลัก
├── pm2.52021.csv
├── pm2.52022.csv
├── pm2.52023_full.csv
├── pm2.52024.csv
└── images/
    ├── missing_heatmap.png
    └── imputation_error.png
```

เมื่อรันจบจะได้ไฟล์เพิ่ม

| ไฟล์ | เนื้อหา |
|---|---|
| `pm25_model_ready.csv` | ข้อมูลหลังคัดสถานีและเติมค่า |
| `pm25_imputed_mask.csv` | `True` = ค่าที่เติม ไม่ใช่ค่าที่วัดได้จริง |
| `station_quality_report.csv` | คุณภาพข้อมูลของทุกสถานี |
| `imputation_evaluation.csv` | ผลวัดความแม่นยำของการเติม |

## 🚀 วิธีใช้งาน

1. เปิด `pm25_data_preparation.ipynb` ใน [Google Colab](https://colab.research.google.com/)
2. ลากไฟล์ CSV ทั้ง 4 ไฟล์ใส่แถบ 📁 ด้านซ้าย
3. เลือก **รันไทม์ → เรียกใช้ทั้งหมด**

## ⚠️ ข้อจำกัด

- ค่า 1,561 ค่า (1.4%) อยู่ในช่วงที่หายเกิน 30 วัน ซึ่งการเติมแม่นยำน้อยลง
- สถานี 90T–93T ไม่มีข้อมูลเกือบ 6 เดือนแรกของปี 2021 ช่วงนั้นจึงเป็นค่าคงที่
- การแก้วันที่ซ้ำเป็น 29 มิ.ย. 2021 เป็นข้อสันนิษฐานจากลำดับแถว
- ข้อมูล ก.ค.–ธ.ค. 2023 มาจากสำเนาบน GitHub ยังไม่ได้เทียบกับต้นฉบับของกรมควบคุมมลพิษโดยตรง
- ยังไม่ได้ตรวจค่าสูงผิดปกติ

## 📚 แหล่งข้อมูล

- [Air4Thai](https://air4thai.pcd.go.th/) กรมควบคุมมลพิษ
- ข้อมูล ก.ค.–ธ.ค. 2023: สำเนาไฟล์ Air4Thai จาก [kajonjack/ce-kmitl-capstone-project](https://github.com/kajonjack/ce-kmitl-capstone-project)
