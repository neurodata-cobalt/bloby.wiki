# _bloby_ pseudocode

1. Read raw TIF image
2. Take (intensity, counts) of the TIF image and provide it to *Gaussian Mixture Model (GMM)* clustering algorithm with k=2 or 3
3. Threshold the raw TIF image using the threshold value of the average of median values of the high intensity and medium (or low in case of k=2) intensity clusters   
4. Perform binary erosion on the thresholded image
5. Find connected components from the eroded image
6. Find centroids using the connected components

## Flow diagram

![Flow Diagram](https://user-images.githubusercontent.com/1017519/34191324-19a2a0f2-e514-11e7-990f-614a6bb334c1.png)