# Interface




# Connection rules
You can connect only input and output pins with each other. Moreover, output pins can have multiple connections, but input pins are limited to one.
# The wire has become red. What happened?
That means that there are some problems with calculating your scheme. 
It happens either when there is a cycle:

![image](https://user-images.githubusercontent.com/30555080/172059259-ac695980-8fc5-4c93-be5a-e8f9aac29a28.png)

or you have an element that is not fully connected:

![image](https://user-images.githubusercontent.com/30555080/172059449-c08d889b-4615-4953-9182-7a8621525660.png)
