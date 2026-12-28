# จำแนกโรคและระยะของโรคในใบมะเขือเทศด้วย CNN

COE67-373 Convolutional Neural Networks · Assignment 1 · มหาวิทยาลัยวลัยลักษณ์

**สมาชิก:** ศุภสัณห์ นัสฐาน 67111633 · วสุธร อังศุภานิช

จำแนกภาพแผลบนใบมะเขือเทศเป็น 9 คลาส = 3 โรค (Early Blight, Leaf Miner, Fusarium) × 3 ระยะ (Initial, Intermediate, Advanced) โดยเปรียบเทียบ CNN ที่ออกแบบเองกับ Transfer learning จาก MobileNetV2

![ตัวอย่างข้อมูล](images/samples.png)

## ผลบนชุด test (815 ภาพ)

| โมเดล | พารามิเตอร์ | Accuracy | Precision | Recall | F1 | ถูกเฉพาะชื่อโรค |
|---|---|---|---|---|---|---|
| CNN ที่ออกแบบเอง | 1.18M | 84.2% | 0.783 | 0.798 | 0.785 | 94.6% |
| **MobileNetV2** | 2.24M | **87.7%** | **0.832** | **0.838** | **0.831** | **96.3%** |

Precision, recall และ F1 เป็นค่าเฉลี่ยแบบ macro

ชุดข้อมูลที่แบ่งมาให้มีภาพ test ทั้งหมดมาจากต้นฉบับที่อยู่ใน train ด้วย จึงแบ่งใหม่ตามภาพต้นฉบับก่อนประเมินผล

![Confusion matrix](images/confusion_matrix.png)

## Grad-CAM

![Grad-CAM](images/gradcam.png)

## ไฟล์

| ไฟล์ | รายละเอียด |
|---|---|
| [Assignment1_Report.pdf](Assignment1_Report.pdf) | รายงาน |
| [Assignment1_Tomato_CNN.ipynb](Assignment1_Tomato_CNN.ipynb) | Notebook พร้อมผลรัน |
| [Assignment1_Slides.pdf](Assignment1_Slides.pdf) | สไลด์นำเสนอ |
| [extra/Tomato_Demo.html](extra/Tomato_Demo.html) | เดโมตรวจภาพทั้งใบด้วย YOLO11s ดาวน์โหลดแล้วเปิดด้วย Chrome หรือ Edge |
| [extra/Tomato_Disease_YOLO_Windows.ipynb](extra/Tomato_Disease_YOLO_Windows.ipynb) | การเทรน YOLO11 ที่ใช้ในเดโม |

## วิธีรัน

1. ดาวน์โหลดชุดข้อมูลจาก https://doi.org/10.17632/s96sc8sh6y.1
2. ติดตั้ง PyTorch ที่รองรับการ์ดจอ แล้ว `pip install scikit-learn matplotlib pandas openpyxl pyyaml pillow jupyterlab`
3. เปิด `Assignment1_Tomato_CNN.ipynb` แก้ `DATASET` ให้ตรงกับโฟลเดอร์ `dataset_Final` แล้วกด Run All

## อ้างอิง

- *Tomato Leaf Damage Progression*, Mendeley Data, doi:10.17632/s96sc8sh6y.1 (CC BY 4.0) ภาพตัวอย่างใน repo นี้มาจากชุดข้อมูลดังกล่าว โดยตัดและปรับขนาด
- Sandler et al. (2018). MobileNetV2: Inverted Residuals and Linear Bottlenecks. CVPR
- Selvaraju et al. (2017). Grad-CAM: Visual Explanations from Deep Networks via Gradient-based Localization. ICCV
- ใช้ Claude (Anthropic) ช่วยเขียนโค้ดและร่างรายงาน
