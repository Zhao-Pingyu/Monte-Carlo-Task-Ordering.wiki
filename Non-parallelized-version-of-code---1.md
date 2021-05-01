# Non-parallelized version of code

The non-parallelized version of code is built simply with the gcc compiler, without any parallelization.

## order-time-importance

For this module, it is assumed that each type of task will only have a chance to appear at the beginning of the execution. The tasks are not weighed by any form of the reward/penalty function. This module is a simple example that the other modules will build upon. The program consists of three parts: order.h, order.c, and main.c. These three programs are also organized into a single program: Task_order_1.c. Therefore, it can be build in two ways in the Linux platform:

gcc order.c main.c -o order-time-importance.exe -lm

or:

gcc Task_order_1.c -o order-time-importance.exe -lm 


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
float Time(struct Task *t, float u, float avg_time, float b); // function for specifying the time for completing a task
float Importance(struct Task *t, float u,float avg_impt, float b); // function for specifying the importance of a task
void swap(struct Task *t1, struct Task *t2); // function for swapping the positions of two tasks 

#endif 
```

The order.c file contains the operations that have been defined by the order.h file. There is a function for swapping the two elements of a structure array, a function for generating the time of completing a task, and a function for generating the importance of a task. The time for completing each task and the importance of each task are sampled from Laplace distributions around the average time and importance of the task type in which it belongs.

```C
#include "order.h"
#include <math.h> 

/* implement functions */
/* function for swapping two elements in a structure array */
void swap(struct Task *t1, struct Task *t2){
	struct Task temp = *t1;
	*t1 = *t2;
	*t2 = temp;
}

/* the time for completion follows a laplace distribution around the average time for completion */
float Time(struct Task *t, float u, float avg_time,float b) {

	if (u<=0.5){
		t->time = avg_time + b*log(2*u) ;
	}
	else{
		t->time = avg_time - b*log(2*(1-u));
	}
	
}

/* the importance of a type of task follows a laplace distribution around the average importance */
float Importance(struct Task *t, float u, float avg_impt, float b){

	if (u<=0.5){
		t->importance = avg_impt + b*log(2*u);
	}
	else{
		t->importance = avg_impt - b*log(2*(1-u));
	}
	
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

Next, the input information will be used to generate the tasks.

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
	for(i=0;i<n;i++){
		if (Task_array[i].exist !=0){
			printf("Time of completion of Task %d is %f \n",i,Task_array[i].time);
			printf("Importance of Task %d is %f \n",i,Task_array[i].importance);
		}
	}
```

Next, specify the deadline of all the tasks. All the tasks have a common deadline, and it is determined by the total of average completion time of all the task types.

```C
	/* set the deadline for all of the tasks */
	deadline = 0;
	for(i=0;i<n;i++){
		deadline += avg_time[i];
	}
```

Select a type of task ordering, by completion time, or by importance. If the user hopes to complete as many tasks as possible within the deadline, then  order the tasks by completion time, so that the shortests tasks will be completed first. If the user hopes to complete as many important tasks as possible, then order the tasks by importance, so that the most important tasks will be completed first.

```C
	/* select the method for ordering each task*/
	printf("How do you want to order the tasks? \n");
	printf("If you want to have as many tasks completed as possible, enter 'a'. \n ");
	printf("If you want to have as many important tasks completed as possible, enter 'b'. \n ");
	char order;
	printf("Enter your choice of task ordering: \n");
	scanf(" %c",&order);
	while(order!='a'&&order!='b'){
		printf("Enter your choice of task ordering: \n");
		scanf(" %c",&order);	
	}
	printf("The type of ordering is %c. \n",order);
```

Finally, order the tasks using the selected method and print out the tasks in order.

```C
	if (order=='a'){
		for(i=0;i<n;i++){
			for(j=i+1;j<n;j++){
				if (Task_array[i].exist == 1 && Task_array[j].exist == 1 && Task_array[i].time>Task_array[j].time){
					
					swap(&Task_array[i],&Task_array[j]);
				}
			}		
		}
	}
	else if (order=='b'){
		for(i=0;i<n;i++){
			for(j=i+1;j<n;j++){
				if (Task_array[i].exist == 1 && Task_array[j].exist == 1 && Task_array[i].importance<Task_array[j].importance){
					
					swap(&Task_array[i],&Task_array[j]);
				}
			}		
		}		
	}
	else{
		printf("Enter your choice of ordering: \n");
		scanf("%c",&order);
	}
		
	/* print out ordered tasks in a list*/
	printf("The list of tasks is performed in the order of : \n");

	k = 0;
	for(i=0;i<n;i++){
		if (Task_array[i].exist == 1) {
			k += 1;
			printf("%d. task type %d \n",k,Task_array[i].type);
			
		}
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
How do you want to order the tasks?
If you want to have as many tasks completed as possible, enter 'a'.
 If you want to have as many important tasks completed as possible, enter 'b'.
 Enter your choice of task ordering:
a
The type of ordering is a.
The list of tasks is performed in the order of :
1. task type 0
2. task type 4
3. task type 3
4. task type 1
```

In this example, task type 2 does not appear, so its importance and time for completion are zero. We can see that the tasks are indeeded ordered from shortest to longest.