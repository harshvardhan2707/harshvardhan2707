# Harshvardhan Aditya

**3D computer vision · Robot perception · Object-centric learning**

I'm an M.S. student in Computer Vision at Carnegie Mellon University. I work with Prof. David Held in the [Robotics Perception and Doing Lab (R-PAD)](https://r-pad.github.io/), where I study how robots can represent individual objects in 3D scenes.

[Email](mailto:haditya@andrew.cmu.edu) · [LinkedIn](https://www.linkedin.com/in/harshvardhan-aditya/)

## What I'm working on

**A model can reconstruct a robot gripper. Did it learn the gripper as an object?**

I study that question using Deep Latent Particles on point clouds and voxel grids. Each particle can represent a local 3D patch with its own position, scale, and appearance. In ALOHA and RLBench manipulation scenes, I inspect which particles cover the gripper, what they reconstruct as it moves, and how much of the robot ends up in the background.

I also compare dense and sparse 3D convolutions. Alongside GPU time and memory, I measure how well particle assignments agree with labeled objects. Two models can earn nearly identical RGB reconstruction scores while grouping the scene very differently.

## Things I've built

- **Multi-camera perception at Metafusion.** I deployed a YOLOv8n seatbelt detector with TensorRT on a Jetson Orin Nano for a real-time, eight-camera system. I also built an annotation pipeline that cut dataset preparation from ten days to two.
- **Pose assessment at C-DAC.** I developed a human pose estimation application for the Morarji Desai National Institute of Yoga that assesses 20 asanas and mudras.
- **Private language model training at Georgia Tech.** I co-developed *Whispered Tuning*, combining personal-data redaction, LoRA, and differentially private fine-tuning. We tested privacy by trying to recover memorized personal information from model outputs.

**Tools I work with** · Python, C++, PyTorch, CUDA, spconv, OpenCV, TensorRT, and RLBench

## Publications

- [Evaluating Privacy Leakage and Memorization Attacks on Large Language Models (LLMs) in Generative AI Applications](https://doi.org/10.4236/jsea.2024.175023) · First author, 2024
- [Whispered Tuning: Data Privacy Preservation in Fine-Tuning LLMs through Differential Privacy](https://doi.org/10.4236/jsea.2024.171001) · Co-author, 2024
- *Music generation using RNNs and LSTMs* · CRC Press, 2023
