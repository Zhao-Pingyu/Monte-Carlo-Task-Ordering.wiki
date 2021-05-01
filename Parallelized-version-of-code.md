#Parallelized version of code

## order-time-importance

The parallelization of code is performed using OpenMP. The parallelized code performs the same task as the non-parallelized version. The parts of code that print out something cannot be parallelized with OpenMP, or else the same thing will be printed out multiple times. There is little in the code that can get parallelized, in this version, only the part that performs the ordering of the tasks is parallelized. The parallelized part is placed into brackets under the line "#pragma omp parallel".

```C
	#pragma omp parallel
	{
	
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
	}
```