Time-series forecasting models are capable to predict future values based on previously observed values.       
Long short-term memory (LSTM) is an artificial recurrent neural network (RNN) architecture used in the field of deep learning.           
Not only it can process a single data point like images, but also entire sequences of data such as speech or video inputs.        
LSTM models are able to store information over a period of time.         
I had build a multi-layer LSTM recurrent neural network to predict the last value of a sequence of values.        
Here I had downloaded the Tesla stock price data from Yahoo finance which is from July 2015  to July 2020.        
Let’s read the data.        
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/1.JPG)           
This is the data which I had downloaded.       
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/2.JPG)           
The next step is to split the data into training and test sets.              
Using MinMaxscaler normalize the data before model fitting. This will boost the performance.        
Now I had reshaped the data into the following format (#values, #time-steps, #1 dimensional output).            
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/3.JPG)                
I had build the LSTM with 50 neurons and 4 hidden layers.I had assigned 1 neuron in the output layer for predicting the normalized stock price.          
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/4.JP)              
Compiling When the fitting is finished.         
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/5.JPG)           
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/6.JPG)         
Prepare the test data (reshape them).              
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/7.JPG)           
Make Predictions using the test set.            
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/8.JPG)            
Let’s visualize the results now:            
![](https://github.com/SAICHANDUALURI/KDM-ICP-12/blob/main/DOCUMENTS.12/9.JPG)         
Here we can easily observe that huge drop in between February and April months of 2020 due to Covid-19 lockdown.          

