# nvb-python-capstone
## NVM Python Summer 2026 Capstone Project


### **What it does** 

This code takes the nvb_cybersecurity_incidents.csv file provided and analyzes it to answer two questions: Which attack types most frequently lead to data loss, and what is the most vulnerable system? To find the answer, my code creates two different graphs (and two more just for fun which I will get to).

- The first graph maps each attack type to the percent chance that it will lead to data loss.
- The second graph maps all attacks across all systems to their chance of resulting in data-loss

- The third graph, just for fun, maps all attacks across all *departments* to their chance of resulting in data-loss.
- The fourth is the most complicated, and took a lot of research to get down. It is a grouped bargraph that maps each attack type to the frequency of each severity ranking.
- Also, just for fun, I made a dataframe that is the "worst-case scenario", that lists all instances where the most vulnerable system in the most vulnerable department gets attacked by the most dangerous attack type


### **Running the code**

To run this code, open the notebook in Google Colab. Upload the dataset file provided, and then run all cells.


### **Skills Demonstrated**

This code demonstrates that I have effectively learned how to analize datasets with pandas and matplotlib.


### **Most Important Takeaway**

The most important thing this code shows is that the Zero-Day Exploit is the most dangerous type with regards to data loss, and should be regarded with the utmost precaution.


### **Author**

Logan Hoffmann · University Of Nebraska - Lincoln · NVB Summer 2026
