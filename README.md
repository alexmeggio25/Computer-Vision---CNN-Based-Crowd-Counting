# CNN-based Approach for Crowd Counting

Crowd counting is essential for public safety, urban planning, and event management.  
This project proposes a **CNN-based approach** for estimating crowd density through **density maps**, using the **Beijing BRT dataset** (fixed-scene images from public transport with varying crowd counts).  

Our method applies **transfer learning** with a pretrained **ResNet18** as a feature extractor, modifying the network structure and adjusting output resolution to balance feature richness and spatial accuracy. The best-performing model combines the first ten layers of ResNet18 as the front-end with **dilated convolution** in the back-end, showing the effectiveness of transfer learning and CNN-based density estimation in real-world scenarios.

## Structure
1. **Groundtruth Density Map Generation**  
   - Dot map localization convolved with an **adaptive Gaussian kernel**.  

2. **Model**  
   - Implementation and training of the best model.  

## Note
Only the code for the **best-performing model** (as described in the report) is provided.
