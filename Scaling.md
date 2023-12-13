# Data Scaling

## 1. Mean-Centering

> Equation:<br>
 out = (metabolite<sub>ij</sub> - mean<sub>j</sub>)<br>

where, metabolite<sub>ij</sub> is the value (e.g., intensity) of metabolite from sample i, for metabolite j in the data set. Mean<sub>j</sub> is the mean intensity of metabolite j in data set, and i represents the sample. 


## 2. Auto-Scaling
> Equation:<br>
 out = (metabolite<sub>ij</sub> - mean<sub>j</sub>)/sd <br>

where, sd is standard deviation of metabolite j in data set. 


## 3. Pareto-Scaling
> Equation: <br>
 out = (metabolite<sub>ij</sub> - mean<sub>j</sub>)/(sd<sup>0.5</sup>) 

## 4. Range-Scaling
> Equation: <br>
 out = (metabolite<sub>ij</sub> - mean<sub>j</sub>)/(range(metabolite<sub>ij</sub>)) 