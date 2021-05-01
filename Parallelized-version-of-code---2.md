## order-penalized
The parallelization of code is performed using OpenMP. The parallelized code performs the same task as the non-parallelized version. The parts of code that print out something cannot be parallelized with OpenMP, or else the same thing will be printed out multiple times. There is little in the code that can get parallelized, in this version, only part of the code that performs the ordering of the tasks is parallelized. The parallelized part is placed into brackets under the line "#pragma omp parallel".

```C
	for(k=0;k<num;k++){
		#pragma omp parallel
		{
		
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
		}
		Task_array[output].exist = 0; // after the task is completed, it no longer exists
		printf("%d. task type %d \n",k,Task_array[output].type);
		time += Task_array[output].time;
		
	}
```