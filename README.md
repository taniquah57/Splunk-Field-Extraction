# Splunk-Field-Extraction
Explored Splunk field extraction and how extracted fields can help organize, filter, and investigate log data.

To inspect the traffic within Splunk, go to search and input Index==*. then go down to index in the interesting fields column. look for source type 
<img width="1532" height="482" alt="image" src="https://github.com/user-attachments/assets/56cbfa92-80da-44b2-b11a-f60a38912d4b" />

To filter the fields, scroll down to 99 more fields. 

<img width="435" height="596" alt="image" src="https://github.com/user-attachments/assets/aa835949-5f0c-4420-aa7a-c7c303c0fe55" />

In the top right corner the box that says yes or no is for the filter to be featured at the top in the selected fields portion 

<img width="1037" height="632" alt="image" src="https://github.com/user-attachments/assets/cc68bed2-51c3-4f0d-ab34-4872bcc74722" />


The selected fields will appear above the interesting fields section on the left side. 

<img width="336" height="162" alt="image" src="https://github.com/user-attachments/assets/7942b3ba-ca25-4d1a-93c5-9c136496aad1" />

Inspect the IP address, by going to the destination IP address in the selected fields. Copy the IP address to follow. 



<img width="548" height="366" alt="image" src="https://github.com/user-attachments/assets/36d1aadf-cae9-4f65-b8dd-0971fac9c77f" />

Go to Virustotal.com or IP info to see the location of the IP address. It provides the country of origin

<img width="757" height="412" alt="image" src="https://github.com/user-attachments/assets/923490f7-6fc2-487c-babf-349392e5c11c" />

To extract the data, go to the event to extract click on the log and select event actions 

<img width="762" height="490" alt="image" src="https://github.com/user-attachments/assets/477235a5-07f6-40d5-91f7-2c182c2a0d5d" />

It will give you an option as a regular expression or delimiters. Regular expression is easier to read.  


<img width="1546" height="592" alt="image" src="https://github.com/user-attachments/assets/61ffbdd2-4317-49da-9ac3-dc7ded0df120" />




<img width="1737" height="517" alt="image" src="https://github.com/user-attachments/assets/f9df8a5c-9521-40ad-86b5-c67526753a67" />

Feel free to inspect from here and when finished click save and finish. 

<img width="1337" height="378" alt="image" src="https://github.com/user-attachments/assets/f70b0bfa-3a94-4f64-8686-ee2134091201" />



To view the extracted data, go to the name of the event you created. 

<img width="1032" height="348" alt="image" src="https://github.com/user-attachments/assets/2bc5269c-7b68-4607-bd07-6795c00b252a" />

To get rid of the extraction, go to settings and fields. 


<img width="696" height="536" alt="image" src="https://github.com/user-attachments/assets/56c6ec08-34ed-4945-bc83-67fdf66fc88e" />

Go to field extractions 



<img width="1176" height="402" alt="image" src="https://github.com/user-attachments/assets/cc62bc4a-0ce9-4a4f-b82d-bf9526244aeb" />

Adjust the owner as the administrator and select delete in the right side 

<img width="1890" height="320" alt="image" src="https://github.com/user-attachments/assets/e4c67903-7a69-4b99-8160-da2203e1f2e0" />

## What I learned 

I learned how to extract fields from Splunk events to make log data easier to search, filter, and investigate. I practiced identifying destination IP addresses, reviewing their location using external tools, and creating custom field extractions using regular expressions and delimiters. I also learned how to manage and remove field extractions when they are no longer needed.

















