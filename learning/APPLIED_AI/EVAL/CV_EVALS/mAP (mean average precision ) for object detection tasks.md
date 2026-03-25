
mAP formula is based on the following sub metrics:

- Confusion Matrix,
    
- Intersection over Union(IoU),
    
- Recall, 
    
- Precision

### [**Confusion Matrix**](https://www.v7labs.com/blog/mean-average-precision#confusion-matrix)

To create a confusion matrix, we need four attributes:

**True Positives (TP)**:  The model predicted a label and matches correctly as per ground truth.

**True Negatives (TN)**: The model does not predict the label and is not a part of the ground truth.

**False Positives (FP)**: The model predicted a label, but it is not a part of the ground truth (Type I Error).

**False Negatives (FN)**: The model does not predict a label, but it is part of the ground truth. (Type II Error).
![[Pasted image 20260206103754.png]]



### [Intersection over Union (IoU)](https://www.v7labs.com/blog/mean-average-precision#intersection-over-union-\(iou\))

Intersection over Union indicates the overlap of the [predicted bounding box coordinates](https://www.v7labs.com/blog/bounding-box-annotation) to the ground truth box. Higher IoU indicates the predicted bounding box coordinates closely resembles the ground truth box coordinates.

![[Pasted image 20260206104048.png]]


**Precision(the quality, condition, or fact of being exact and accurate.)**

out of all the positive prediction (TP + FP) how well  we can find the true positives 

### The Formula
**"When the model claims it found something, how often is it actually right?"**
In math terms, it looks like this:

$$\text{Precision} = \frac{TP}{TP + FP}$$


**Recall**

how much correctly you can recall from the learning 

$$\text{Recall} = \frac{TP}{TP + FN}$$


How to calculate the maP
Here is a summary of the steps to calculate the AP:  
  

1. Generate the prediction scores using the model.
    
2. Convert the prediction scores to class labels.
    
3. Calculate the confusion matrix—TP, FP, TN, FN.
    
4. Calculate the precision and recall metrics.
    
5. Calculate the area under the precision-recall curve.
    
6. Measure the average precision.  
      
    

The mAP is calculated by finding Average Precision(AP) for each class and then average over a number of classes.

