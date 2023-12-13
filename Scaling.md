# Data Scaling

## 1. Mean-Centering

> Equation:<br>
 out = (x<sub>ij</sub> - mean<sub>j</sub>)<br>

where, x<sub>ij</sub> is the measure (e.g., intensity) of data object from sample i, for data object j in the data set. Mean<sub>j</sub> is the mean intensity of data object j in data set, and i represents the sample. 


## 2. Auto-Scaling
> Equation:<br>
 out = (x<sub>ij</sub> - mean<sub>j</sub>)/sd <br>

where, sd is standard deviation of data object j in data set. 


## 3. Pareto-Scaling
> Equation: <br>
 out = (metabolite<sub>ij</sub> - mean<sub>j</sub>)/(sd<sup>0.5</sup>) 

## 4. Range-Scaling
> Equation: <br>
 out = (metabolite<sub>ij</sub> - mean<sub>j</sub>)/(range(metabolite<sub>ij</sub>)) 