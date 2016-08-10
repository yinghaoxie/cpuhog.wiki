#define _GNU_SOURCE
#include <sched.h>
#include <time.h>
#include <unistd.h>
#include <pthread.h>
#include <sys/time.h>
#include <sys/resource.h>

#define NR 1024
void *func(void* arg)
{
	long i=0;
	int delay = *( int*) arg;
        while(1)
	{
		for(i=0 ;i<100000000;++i);
		usleep(delay);
	}
}
int main(int args, char* argv[])
{
        int i;
        pthread_t tds[NR];
        cpu_set_t *mask;
        size_t size;
	int	nrcpus = 1024;
	int pid=0;
	int delay=0;
	int worker=12;
	mask = CPU_ALLOC(nrcpus);
	size = CPU_ALLOC_SIZE(nrcpus);
	CPU_ZERO_S(size, mask);
	if(args < 4) {
		perror("3 args:vhost pid: usleep time:cpus");
		return -1;
	}
	
	pid = atoi(argv[1]);
	delay = atoi(argv[2]);
	worker = atoi(argv[3]);
	printf("worker is %d\n",worker);
	if( setpriority(PRIO_PROCESS, 0, -10) == -1) {
		perror("setpriority");
		return -1;
	}

	if(sched_getaffinity(pid, size, mask) == -1) {
		perror("sched_getaffinity");
		return -1;
	}
	if(sched_setaffinity(0, size, mask) == -1) {
		perror("sched_getaffinity");
		return -1;
	}
	if(sched_getaffinity(0, size, mask) == -1) {
		perror("sched_getaffinity");
		return -1;
	}
	for ( i = 0; i < nrcpus; i++ ) {
		   if ( CPU_ISSET_S(i, size, mask) ) {
				   printf("32365 %d is set\n", (i+1));
		   }
	}
	CPU_FREE(mask);
	
	for(i=0;i < worker; ++i) {
	printf("thread %d\n",i);
        if(pthread_create(&tds[i], NULL, func, &delay))
		perror("pthread");
	}
	func(&delay);

}