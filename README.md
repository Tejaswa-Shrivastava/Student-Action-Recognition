# Student-Action-Recognition
This project focuses on recognizing different student actions in a classroom to help evaluate participation and improve teaching quality. It uses YOLOv7 combined with Bi-Level Routing Attention (BRA) to achieve improved feature extraction, higher accuracy, and better performance in real classroom environments.

🔍 What the Model Detects

The system is capable of identifying a wide range of student activities, including hand raising, reading, writing, discussing, listening, turning the head, teaching, and standing. These actions are detected directly from classroom images with an attention-enhanced version of the YOLOv7 architecture.

🧠 How It Works

A custom set of annotated classroom photos is used to train and test the model. The integration of the BRA attention mechanism allows the network to focus more effectively on relevant regions, making it particularly strong in dense or partially occluded classroom scenes where traditional models struggle.

📈 Performance

The experimental results show that the YOLOv7-BRA model achieves a mean average precision (mAP) of 0.92, demonstrating both high accuracy and improved robustness. It performs especially well in handling occlusions and detecting complex student actions in crowded classrooms.

🎯 Summary

This system provides a reliable foundation for smart classroom monitoring, automated participation analysis, and enhanced educational evaluation. It supports the development of intelligent teaching environments by offering accurate and efficient student action recognition.
