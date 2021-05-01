## order-penalized

For this module, it is assumed that each type of task will only have a chance to appear at the beginning of the execution. The tasks are weighed by the reward/penalty function. This module is built upon the order-time-importance module and is the basis for the order-recur-penalized module. The program consists of three parts: order.h, order.c, and main.c. These three programs are also organized into a single program: Task_order_2.c. Therefore, it can be build in two ways in the Linux platform:

gcc order.c main.c -o order-penalized.exe -lm

or:

gcc Task_order_1.c -o order-penalized.exe -lm 

The -lm flag indicates linking to the math library in C. Although the math.h file is already included, the program still needs to link to the math library in order to be successfully built.

Here is the content of the header file that defines the tasks' attributes and operations(interface):

```C
#ifndef ORDER_H
#define ORDER_H

/* Task's attributes */
struct Task{
    int exist; // flag that shows whether a task exists or not: 1 means exists, 0 means does not exist
    float time; // specifies the time for completing the task
    float importance; // specifies the importance of the task
    int type; // specifies the task type id for printing
};

/* Tasks's operations (interface) */
void Time(struct Task *t, float u, float avg_time, float b); // function for specifying the time for completing a task
void Importance(struct Task *t, float u,float avg_impt, float b); // function for specifying the importance of a task
float penalty(float time, float time_task, float deadline); // penalty function scaled by the importance of a task and the time it is completed if executed

#endif 
```

The order.c file contains the operations that have been defined by the order.h file. There is a function for swapping the two elements of a structure array, a function for generating the time of completing a task, and a function for generating the importance of a task. The time for completing each task and the importance of each task are sampled from Laplace distributions around the average time and importance of the task type in which it belongs.

```C
#include "order.h"
#include <math.h> 

/* the time for completion follows a laplace distribution around the average time for completion */
void Time(struct Task *t, float u, float avg_time,float b) {

	if (u<=0.5){
		t->time = avg_time + b*log(2*u) ;
	}
	else{
		t->time = avg_time - b*log(2*(1-u));
	}
	
}

/* the importance of a type of task follows a laplace distribution around the average importance */
void Importance(struct Task *t, float u, float avg_impt, float b){

	if (u<=0.5){
		t->importance = avg_impt + b*log(2*u);
	}
	else{
		t->importance = avg_impt - b*log(2*(1-u));
	}
	
}

/* the function for calculating the penalty of a task according to the time */
/* the time function is y=-t^2, centered at the deadline, and the penalty of a task is the derivative of the time function multiplied by the importance of the task*/
float penalty(float time, float time_task, float deadline){
	return 2*(deadline-time_task-time);
}
```

The main.c file executes the program. First, it asks the user to input the number of task types, and for each task type, the average importance, average time for completion, and the probability of appearance. These information are stored in arrays and used later to generate the tasks that will appear at the beginning of the execution. To keep it simple, the average time (hour) and importance and limited within 10. A structure array is defined  in order to store all the tasks that will appear.

```C
#include "order.h"
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

int main() {
 
    int n;
    /* Enter the number of task types */
    printf("Please enter the number of task types:\n");
    scanf("%d",&n); /* store the number of task types in the variable n */
    printf("The number of task types is %d \n",n);
    
    /* define variables */
    float avg_time[n]; // for every type of task, the average completion time
    float avg_impt[n]; // for every type of task, the averge importance
    float prob[n]; // for every type of task, the probability of appearing 
    int i,j,k; // variable counters
    int deadline; // the deadline indicates the number of hours after the tasks appear  
	 
    struct Task Task_array[n];
    
	/* Enter the average time of completion for each type of task */
	/* Enter the average importance for each type of task */
	/* Generate the probability of appearance of each type of task by random */
	for(i=0;i<n;i++){
		printf("Enter the average time of completion of task type %d \n:",i);
		scanf("%f",&avg_time[i]);
		while (avg_time[i]<=0 || avg_time[i]>10){
			printf("Average time must be greater than 0, less than 10. \n");
			printf("Enter the average time of completion of task type %d \n:",i);
			scanf("%f",&avg_time[i]);
		}
		printf("Enter the average importance of task type %d \n:",i);
		scanf("%f",&avg_impt[i]);
		while (avg_impt[i]<=0 || avg_impt[i]>10){
			printf("Average importance must be greater than 0, less than 10. \n");
			printf("Enter the average importance of task type %d \n:",i);
			scanf("%f",&avg_time[i]);
		}
		printf("Enter the probability of appearance of task type %d \n:",i);		
		scanf("%f",&prob[i]);
		while (prob[i]<=0 || prob[i]>=1){
			printf("Probability must be greater than 0, less than or equal to 1. \n");
			printf("Enter the probability of appearance of task type %d \n:",i);
			scanf("%f",&prob[i]);
		}
	}
```

Next, the input information will be used to generate the tasks. After generating all the task, the number of tasks that are generated need to be determined.

```C
    /* Specify whether or not each type of task appears, the time for completing each task, and the importance of each task */
    for(i=0;i<n;i++){
    	float p = rand()/((float)RAND_MAX);
    	float u = rand()/((float)RAND_MAX);
    	//printf("u = %f \n ",u);
    	Task_array[i].type = i;
    	if (p < prob[i]){
    		Task_array[i].exist = 1;
    		Time(&Task_array[i], u, avg_time[i], avg_time[i]*0.1);
    		Importance(&Task_array[i], u, avg_impt[i], avg_impt[i]*0.1);
    		
		}
		else {
			Task_array[i].exist = 0;
			Task_array[i].time = 0;
			Task_array[i].importance = 0;
		}
		printf("The time for completion for task type %d is %f\n",i,Task_array[i].time);
		printf("The importance of task type %d is %f\n",i,Task_array[i].importance);
    	
	}
	
	/* output the time for completing each task and the importance of each task */
	/* get the number of existing tasks */
	int num = 0;
	for(i=0;i<n;i++){
		if (Task_array[i].exist != 0){
			printf("Time of completion of Task %d is %f \n",i,Task_array[i].time);
			printf("Importance of Task %d is %f \n",i,Task_array[i].importance);
			num += 1;
		}
	}
```

Next, specify the deadline of all the tasks. All the tasks have a common deadline, and it is determined by the total of average completion time of all the task types, and rounding up, so that it will be more convenient for reward/penalty calculation.

```C
	/* set the deadline for all of the tasks */
	deadline = 0;
	for(i=0;i<n;i++){
		deadline += avg_time[i];
	}
	deadline = ceil(deadline); // round up to whole hours
```

Order the tasks based on the reward/penalty function. In the beginning of execution, select the task, if completed, will give the highest reward out of all of the tasks. Execute the selected task, and select the next task that, if completed, will give the highest reward out of the remaining tasks. Continue in the same way, until all of the tasks are completed.

```C
	/* order the tasks by importance and print them out by order*/
	/* the importance here is scaled by penalty function */
	int output; // the index of the task to be output
	float max; // the variable storing the most important task at the moment, the task to be output
	float time = 0; // the total time elapsed
	printf("The list of tasks is performed in the order of : \n");
	for(k=0;k<num;k++){
		for(i=0;i<n;i++){
			if (Task_array[i].exist == 1){
				max = Task_array[i].importance * penalty(time,Task_array[i].time,deadline);
				output = i;
			}
			for(j=i+1;j<n;j++){
				if (Task_array[j].exist == 1&&Task_array[j].importance * penalty(time,Task_array[j].time,deadline) > max){
					max = Task_array[j].importance * penalty(time,Task_array[j].time,deadline);
					output = j;
				}
			}
			
		}
		Task_array[output].exist = 0; // after the task is completed, it no longer exists
		printf("%d. task type %d \n",k,Task_array[output].type);
		time += Task_array[output].time;
		
	}
	
}
```

Here is an example output:
```
Please enter the number of task types:
5
The number of task types is 5
Enter the average time of completion of task type 0
:3
Enter the average importance of task type 0
:2
Enter the probability of appearance of task type 0
:0.89
Enter the average time of completion of task type 1
:4
Enter the average importance of task type 1
:2
Enter the probability of appearance of task type 1
:0.93
Enter the average time of completion of task type 2
:5
Enter the average importance of task type 2
:1
Enter the probability of appearance of task type 2
:0.87
Enter the average time of completion of task type 3
:3
Enter the average importance of task type 3
:0.3
Enter the probability of appearance of task type 3
:0.59
Enter the average time of completion of task type 4
:3
Enter the average importance of task type 4
:2.5
Enter the probability of appearance of task type 4
:0.65
The time for completion for task type 0 is 2.928814
The importance of task type 0 is 1.952543
The time for completion for task type 1 is 4.363409
The importance of task type 1 is 2.181704
The time for completion for task type 2 is 0.000000
The importance of task type 2 is 0.000000
The time for completion for task type 3 is 3.230658
The importance of task type 3 is 0.323066
The time for completion for task type 4 is 3.034266
The importance of task type 4 is 2.528555
Time of completion of Task 0 is 2.928814
Importance of Task 0 is 1.952543
Time of completion of Task 1 is 4.363409
Importance of Task 1 is 2.181704
Time of completion of Task 3 is 3.230658
Importance of Task 3 is 0.323066
Time of completion of Task 4 is 3.034266
Importance of Task 4 is 2.528555
The list of tasks is performed in the order of :
0. task type 4
1. task type 3
2. task type 1
3. task type 0
```

We can see that important tasks tend to get executed first.