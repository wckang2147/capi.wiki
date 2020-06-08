Welcome to the capi wiki!
2020/06/08 20:41 http://blog.naver.com/iwckang/221994298456
알고리즘
기술
가장 긴 팰린드롬 추출
http://chanhaeng.blogspot.com/2018/11/substring.html
가장 긴 팰린드롬 부분 문자열(substring)
https://www.geeksforgeeks.org/longest-palindrome-substring-set-1/ 한 문자열이 주어진다면, 팰린드롬인 가장
긴 문자열을 찾아라. 예르륻ㄹ어, 만약 주어진 문자열이 "forgeeksskeegfor"...
chanhaeng.blogspot.com
최단 경로
https://kaspyx.tistory.com/64
다익스트라(dijkstra) 알고리즘
/* written by kaspy (kaspyx@gmail.com) */ 방향이 있는 그래프에서 꼭지점들을 연결하는 비용이 할당되었을때 임의
의 꼭지점에서 다른 꼭지점으로 가는 경로들 중에서 비용이 가장 적게 드는 경로, 즉 두 정점..
kaspyx.tistory.com
1 · Jerry
2020/06/08 20:40 http://blog.naver.com/iwckang/221994297781
매크로
기술
#define ARRAY_SIZE(x) ( sizeof((x))/sizeof((x)[0]) ) // 배열의 길이
#define ABS(x) ( ((x)<0)?-(x):(x) ) // 절대값
#define SQUARE(x) ( (x)*(x) ) // 제곱근
#define UPCASE(c) ( ((c)>='a'&&(c)<='z')?(c)-('a'-'A'):(c) ) // 소문자 -> 대문자
#define LOWCASE(c) ( ((c)>='A'&&(c)<='z')?(c)+('a'-'A'):(c) ) // 대문자 -> 소문자
#define MAX(x,y) ( (x)>(y)?(x):(y) ) // 최대 값
#define MIN(x,y) ( (x)<(y)?(x):(y) ) // 최소 값
#define ARRAY_LEN(X) (sizeof(X)/sizeof(X[0]))
2 · Jerry
2020/06/08 20:40 http://blog.naver.com/iwckang/221994297479
Add Set
기술
int addSet(char set[][20], char *buf, int size)
{
int i;
printf("buf = %s\n", buf);
for (i=0; i<size;i++)
{
if ( strcmp(buf, set[i] ) == 0 )
{
return size;
}
}
strcpy (set[i] , buf);
printf("set[%d] = %s, buf = %s\n", i, set[i], buf);
return size+1;
}
신고
3 · Jerry
2020/06/08 20:39 http://blog.naver.com/iwckang/221994297064
디버깅 프린트
기술
디버깅을 위한 프린트문 설정
#define DEBUG
//#undef DEBUG
#ifdef DEBUG
#define d_printf(fmt, args...) fprintf(stderr, "[%s:%d:%s()]: " fmt, \
__FILE__, __LINE__, __func__, ##args)
#else
#define d_printf(fmt, args...)
#endif
4 · Jerry
2020/06/08 20:38 http://blog.naver.com/iwckang/221994296467
String을 Delimeter로 구분
기술
input string을 delim으로 구분하여 array에 저장
typedef struct {
char name[1024];
char value[1024];
} t_input;
t_input condition[1024] = { 0, };
int index_cond = 0;
void parseInput(char *input, char *delim)
{
char *buf ;
buf = strtok((char*)input, delim);
strcpy( condition[index_cond].name , buf);
buf = strtok(NULL, delim);
strcpy( condition[index_cond].value , buf);
index_cond++;
}
void parseInput2(char *buf)
{
while ( fgets(buf, 1024, fp) != NULL )
{
removeLineFeed(buf);
d_printf("Read Line\n");
5 · Jerry
sscanf(buf, "%[^#]#%[^#]#%[^#]#%[^#]#%[^#]", log[i].date , log[i].time, log[i].name, log[i].category,
log[i].comments);
d_printf("%s %s %s %s Comments = %s\n", log[i].date , log[i].time, log[i].name, log[i].category,
log[i].comments);
i++;
}
}
6 · Jerry
2020/06/08 20:38 http://blog.naver.com/iwckang/221994296114
Glist 사용법
기술
GSList* list = NULL; // 선언, 생성
list = g_slist_append(list, "first"); // 아이템을 뒤에 추가
list = g_slist_prepend(list, "first"); // 아이템을 맨 처음에 추가
list = g_slist_remove(list, "first"); // 아이템 한 개삭제
list = g_slist_remove_all(list, "third"); // 동일한 아이템 모두 삭제
g_slist_length(list); // 리스트 길이 구하기
list->data; // 첫 번째 아이템 가져오기
g_slist_last(list)->data; // 마지막 아이템 가져오기
g_slist_nth_data(list, 1); // n번째 아이템 가져오기, 여기서는 두 번째 아이템(0 base)
g_slist_next(list)->data; // 두 번째 아이템 가져오기
g_slist_free(list); // 메모리 해제
typedef struct {
char* name;
int shoe_size;
} Person;
Person* fred = g_new(Person, 1); // Person스트럭처 1개 메모리 할당 Person* fred =
(Person*)malloc(sizeof(Person));
GSList* both = g_slist_concat(list1, list2); // GSList 2개를 합친다
GSList* reversed = g_slist_reverse(both); // 리스트를 뒤집는다. 원래 리스트의 마지막 아이템이 처음(reversed-
>data)으로 간다.
[Simple Iteration]
GSList* list = NULL, *iterator = NULL;
for (iterator = list; iterator; iterator = iterator->next) { // 리스트 탐색
printf("Current item is '%s'\n", iterator->data);
}
7 · Jerry
[sort]
gint my_comparator(gconstpointer item1, gconstpointer item2) {
return g_ascii_strcasecmp(item1, item2);
}
list = g_slist_sort(list, (GCompareFunc)my_comparator);
[Find Element]
1.
GSList* item = g_slist_find(list, "second");
printf("This should be the 'second' item: '%s'\n", item->data);
2.
gint my_finder(gconstpointer item) {
return g_ascii_strcasecmp(item, "second");
}
item = g_slist_find_custom(list, NULL, (GCompareFunc)my_finder);
printf("Again, this should be the 'second' item: '%s'\n", item->data);
[insert]
g_slist_insert(list, "Boston ", 1);
list = g_slist_insert_before(list, g_slist_nth(list, 2), "Chicago ");
list = g_slist_insert_sorted(list, "Denver ", (GCompareFunc)g_ascii_strcasecmp);
#include <gmodule.h>
// List 사용법 (기본 입출력)
static void itr_print(gpointer value, gpointer user_data){ // 반복출력 함수
printf("%s\n", (char *)value);
}
void main ()
{
int i;
char* pTemp;
GPtrArray* al = g_ptr_array_new(); // GPterArray 포인터 할당
g_ptr_array_add(al, g_strdup("MMMM MMMM")); // 데이터 입력
8 · Jerry
g_ptr_array_add(al, g_strdup("BBB BBB"));
g_ptr_array_add(al, g_strdup("CC CC"));
g_ptr_array_add(al, g_strdup("BBB DDD"));
g_ptr_array_add(al, g_strdup("KKK KKK"));
g_ptr_array_foreach(al, (GFunc)itr_print, NULL); // 출력 방식(전체출력)
printf("\n");
g_ptr_array_remove_index(al, 2); // 3번째 (Index 2) 데이터 삭제
for(i=0; i<al->len; i++) // 출력 방식(개별출력)
{
pTemp = g_ptr_array_index(al, i);
printf("%s\n", pTemp);
}
g_ptr_array_free(al, TRUE); // 메모리 해제
}
---- List 정렬 ----------------------------------------------------------------------------
static int compare_name(gpointer a, gpointer b){ // 정렬 비교(오름차순)
int *x = (int *)a; int *y = (int *)b;
return strcmp((char *)*x, (char *) *y);
}
static int compare_name_reverse(gpointer a, gpointer b){ // 정렬 비교(내림차순)
int *x = (int *)a; int *y = (int *)b;
return strcmp((char *)*y, (char *) *x);
}
static void itr_print(gpointer value, gpointer user_data){ // 반복출력 함수
printf("%s\n", (char *)value);
}
void main (void)
{
GPtrArray* al = g_ptr_array_new(); // GPterArray 포인터 할당
g_ptr_array_add(al, g_strdup("MMMM MMMM")); // 데이터 입력
g_ptr_array_add(al, g_strdup("BBB BBB"));
g_ptr_array_add(al, g_strdup("CC CC"));
g_ptr_array_add(al, g_strdup("BBB DDD"));
9 · Jerry
g_ptr_array_add(al, g_strdup("KKK KKK"));
g_ptr_array_sort(al, (gpointer)compare_name); // 정렬시 비교방법 선택
g_ptr_array_foreach(al, (GFunc)itr_print, NULL); // 출력 방식(전체출력)
printf("\n");
g_ptr_array_sort(al, (gpointer)compare_name_reverse); // 정렬시 내림차순 선택
g_ptr_array_foreach(al, (GFunc)itr_print, NULL); // 출력 방식(전체출력)
g_ptr_array_free(al, TRUE);
}
-----여러 데이터 정렬 ----------------------------------------------------------------------------------------------------
#include <stdio.h>
#include <glib.h>
typedef struct _DATA {
int item;
char* name;
int price;
double value;
} DATA;
int compare_items (gpointer, gpointer);
void printAll (gpointer, gpointer);
DATA data [] = {{7143, "aaa", 1231234, 235.5},
{5231, "bbb", 532458, 238.75},
{8751, "ccc", 872654, 125.47},
{2354, "ddd", 87542, 564.4}};
int main(void)
{
GPtrArray* a = g_ptr_array_new ();
g_ptr_array_add (a, &data[0]);
g_ptr_array_add (a, &data[1]);
g_ptr_array_add (a, &data[2]);
g_ptr_array_add (a, &data[3]);
g_ptr_array_sort (a, (GCompareFunc) compare_items);
g_ptr_array_foreach (a, printAll, (gpointer) NULL);
10 · Jerry
return 0;
}
gint compare_items (gpointer a, gpointer b) {
DATA* alpha = *(DATA **) a;
DATA* beta = *(DATA **) b;
return (gint) (alpha->item - beta->item);
}
void printAll (gpointer a, gpointer b) {
DATA* alpha = (DATA*) a;
printf ("item : %d, name : %s, price : %d, value : %lf\n", alpha -> item, alpha -> name, alpha -> price, alpha
-> value);
return;
}
11 · Jerry
2020/06/08 20:37 http://blog.naver.com/iwckang/221994295159
유효한 날짜 포맷
기술
유효한 날짜 포맷 검사하기 기능
https://kimgagakk.tistory.com/494
12 · Jerry
2020/06/08 20:36 http://blog.naver.com/iwckang/221994294760
Pthread 기반 서버클라이언트
기술
서버 코드
#include <stdio.h>
#include <stdlib.h>
#include <io.h>
#include <errno.h>
#include <dirent.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <pthread.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <arpa/inet.h>
#include <netinet/in.h>
#include <unistd.h>
#include <string.h>
#define TRUE 1
#define FALSE 0
#define MAXLINE 1024
#define LISTENQ 10
#define THREAD_NUM 5
void *thread_func(void *arg);
int cntNum = 0;
int result = 0;
13 · Jerry
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
void main(int argc, char *argv[])
{
printf("Main Start...\n");
struct sockaddr_in servaddr, cliaddr;
int listen_sock, accept_sock[THREAD_NUM];
int addrlen = sizeof(servaddr);
int i, status ;
pthread_t tid[THREAD_NUM];
pid_t pid;
// Open Socket...
if((listen_sock = socket(PF_INET, SOCK_STREAM, 0)) < 0)
{
perror("socket Fail");
exit(0);
}
memset(&servaddr, 0, sizeof(servaddr));
servaddr.sin_family = AF_INET;
servaddr.sin_addr.s_addr = htonl(INADDR_ANY);
servaddr.sin_port = htons(3317); // htons(atoi(argv[1]));
// Bind Socket...
if(bind(listen_sock, (struct sockaddr *)&servaddr, sizeof(servaddr)) < 0)
{
perror("bind Fail");
exit(0);
}
while (1)
{
14 · Jerry
printf("Wait Client..\n");
listen (listen_sock, LISTENQ);
accept_sock[cntNum] = accept (listen_sock, (struct sockaddr*)&cliaddr, &addrlen);
if (accept_sock[cntNum] < 0)
{
printf("accept error\n");
exit(0);
}
if ( status = pthread_create (&tid[cntNum], NULL, &thread_func, (void *) & accept_sock[cntNum] ) )
{
printf("Thread Error\n");
exit(0);
}
}
}
void *thread_func(void *arg)
{
int accept_sock ;
char buf[1024];
accept_sock = (int) *((int*) arg);
while (1)
{
read (accept_sock, &buf, 1024);
printf("Received value = %s\n", buf);
if (strcmp(buf, "Q") == 0)
{
break;
}
pthread_mutex_lock(&lock);
result++;
15 · Jerry
pthread_mutex_unlock(&lock);
write (accept_sock, &result, 4);
}
printf("Close socket\n");
close (accept_sock);
}
////////////////////////////////////////////////////////////////
// 클라이언트 코드
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <arpa/inet.h>
#include <netinet/in.h>
#include <unistd.h>
#include <time.h>
#define MAXLINE 1024
#define TOTALFORK 5
void createClient(char *port, char *serverIP);
int main(int argc, char *argv[])
{
char serverIP = "172.0.0.1";
int port = 3317;
struct sockaddr_in servaddr;
int len = sizeof(servaddr);
int sockfd, cNum;//cNum 연결 번호
char buf[1024];
16 · Jerry
printf("1\n");
if((sockfd = socket(AF_INET, SOCK_STREAM, 0)) < 0) {
perror("socket fail");
exit(0);
}
printf("2\n");
memset(&servaddr, 0, len);
printf("3\n");
servaddr.sin_family = AF_INET;
printf("4\n");
inet_pton(AF_INET, "127.0.0.1", &servaddr.sin_addr);
printf("5\n");
servaddr.sin_port = htons(port);
printf("6\n");
printf("7\n");
if(connect(sockfd, (struct sockaddr *)&servaddr, len) < 0) {
perror("connect fail!!!!!!!!!\n");
exit(0);
}
while (1)
{
gets(buf);
write(sockfd, buf, strlen(buf)+1);
if (strcmp(buf, "Q")==0)
break;
int buf2=0;
read(sockfd, &buf2, 4);
printf("Server received : %d\n", buf2);
}
17 · Jerry
close(sockfd);
}
18 · Jerry
2020/06/08 20:36 http://blog.naver.com/iwckang/221994294006
C API 샘플사이트
기술
TCP 통신 모듈 등
https://downman.tistory.com/
Tail 구현 등
https://www.joinc.co.kr/w/Site/Code/C/tail
19 · Jerry
2020/06/08 20:35 http://blog.naver.com/iwckang/221994293621
fork를 이용한 socket client 기능
기술
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <arpa/inet.h>
#include <netinet/in.h>
#include <unistd.h>
#include <time.h>
#define MAXLINE 1024
#define TOTALFORK 5
void clientStart(char *portCh, char *serverIPCh);
int main(int argc, char *argv[])
{
char buf[1024];
pid_t pid;
memset (buf, 0x00, strlen(buf));
pid = fork();
if (pid < 0) {
perror ("Fork Error\n");
return -1;
}
if (pid == 0)
20 · Jerry
{
clientStart("3317", "172.0.0.1");
}
else
{
while (1)
{
wait(NULL);
exit(0);
/* gets(buf);
if (strcmp("Q", buf) == 0 )
{
return 0;
}
printf("%s\n", buf);
*/
}
}
}
void clientStart(char *portCh, char *serverIPCh)
{
char serverIP = "172.0.0.1";
int port = 3317;
int runProcess = 0;
struct sockaddr_in servaddr;
int len = sizeof(servaddr);
int sockfd, cNum;//cNum 연결 번호
char buf[1024];
if((sockfd = socket(AF_INET, SOCK_STREAM, 0)) < 0) {
perror("socket fail");
21 · Jerry
exit(0);
}
memset(&servaddr, 0, len);
servaddr.sin_family = AF_INET;
inet_pton(AF_INET, "127.0.0.1", &servaddr.sin_addr);
servaddr.sin_port = htons(port);
if(connect(sockfd, (struct sockaddr *)&servaddr, len) < 0) {
perror("connect fail!!!!!!!!!\n");
exit(0);
}
char buf2[1024];
strcpy(buf, "SEND");
while (1)
{
write(sockfd, buf, strlen(buf)+1);
read(sockfd, buf2, 1024);
printf("Server Sent : %s\n", buf2);
if (strncmp(buf2, "Q", 1)==0)
{
printf("Received Q\n");
exit(0);
}
}
close(sockfd);
}
22 · Jerry
2020/06/08 09:39 http://blog.naver.com/iwckang/221993624231
기본 Thread
기술
#include <stdio.h>
#include <stdlib.h>
#include <io.h>
#include <errno.h>
#include <dirent.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <pthread.h>
#define TRUE 1
#define FALSE 0
static pthread_t p_thread;
static int thr_id;
static int thr_exit = TRUE;
pthread_mutex_t mutex_var;
void *t_function(void *data )
{
int i=0;
pthread_mutex_lock(&mutex_var);
while (thr_exit != TRUE || i < 10)
{
// Thread logic
printf("Thread1 = %d\n", i++);
sleep (1); // Context Switching
}
pthread_mutex_unlock(&mutex_var);
23 · Jerry
pthread_exit((void*) 0);
}
void start_thread()
{
thr_exit = FALSE;
thr_id = pthread_create(&p_thread, NULL, t_function, NULL);
}
void end_thread()
{
thr_exit = TRUE;
pthread_join (p_thread, (void **) NULL);
}
void main() {
printf("Hello\n");
pthread_mutex_init(&mutex_var, NULL);
start_thread();
// Main Logic
for (int i=0;i<10;i++)
{
printf("Main = %d\n", i);
sleep(1); // Context Switching
}
end_thread();
}
24 · Jerry
2020/06/08 09:38 http://blog.naver.com/iwckang/221993623668
버블정렬
기술
int array[4][4] = {9, 4, 55, 22, 32, 21, 12, 53, 33, 65, 34, 99, 12, 10, 1, 3 };
int arraySize = 4;
for (int cnt=0; cnt < arraySize ; cnt++)
{
for (int i=0; i<arraySize; i++)
{
for (int j=i+1; j<arraySize; j++)
{
if(array[cnt][i] > array[cnt][j])
{
int tmp = array[cnt][i];
array[cnt][i] = array[cnt][j];
array[cnt][j] = tmp;
}
}
}
}
for (int cnt=0; cnt < arraySize ; cnt++)
{
for (int i=0; i<arraySize; i++)
{
for (int j=i+1; j<arraySize; j++)
{
if(array[i][cnt] > array[j][cnt])
{
int tmp = array[i][cnt];
array[i][cnt] = array[j][cnt];
array[j][cnt] = tmp;
}
25 · Jerry
}
}
}
26 · Jerry
2020/06/08 09:38 http://blog.naver.com/iwckang/221993623113
문자열 개행문자 제거
기술
void removeLineFeed(char *strBuf)
{
char *pos = NULL;
if ((pos = strchr(strBuf, '\n')) != NULL)
*pos = '\0';
if ((pos = strchr(strBuf, '\r')) != NULL)
*pos = '\0';
}
fgets(strBuf, 1024, pRead);
removeLineFeed(strBuf);
char* input;
char* line_p;
fgets(input, 100, fp);
if((line_p = strchr(input, '\n')) != NULL)*line_p ='\0';
if((line_p = strchr(input, '\r')) != NULL)*line_p ='\0';
27 · Jerry
2020/06/08 09:37 http://blog.naver.com/iwckang/221993622218
종류 별 QSORT
기술
#include <stdio.h>
#include <stdlib.h>
#include <io.h>
#include <errno.h>
#include <dirent.h>
#include <sys/types.h>
#include <sys/stat.h>
int compareInt(const void *a, const void *b) // 오름차순 비교 함수 구현
{
int num1 = *(int *)a;
int num2 = *(int *)b;
if (num1 < num2) // a가 b보다 작을 때는 -1
return -1;
if (num1 > num2) // a가 b보다 클 때는 1
return 1;
return 0; // a와 b가 같을 때는 0 반환
}
int compareStr (const void * a, const void * b)
{
char const **aa = (char const **)a;
char const **bb = (char const **)b;
28 · Jerry
return strcmp(*aa, *bb);
}
int compareCh (const void * a, const void * b)
{
char const *aa = (char const *)a;
char const *bb = (char const *)b;
return (*aa - *bb);
}
typedef struct {
int index;
char name[20];
} t_str;
int compareStruct (const void * a, const void * b)
{
t_str *A = (t_str *)a;
t_str *B = (t_str *)b;
// 이름 순
//return ( strcmp(A->name, B->name) );
// 인덱스 낮은 순
//return ( A->index - B->index );
// 인덱스 높은 순
return ( B->index - A->index );
}
void main()
{
setvbuf(stdout,NULL, _IONBF,0);
29 · Jerry
setvbuf(stderr,NULL, _IONBF,0);
int numArr[10] = { 1000, 400, 50, 55, 23, 17, 10, 330, 106, 900 };
qsort(numArr, sizeof(numArr) / sizeof(int), sizeof(int), compareInt);
for (int i = 0; i < 10; i++)
{
printf("%d ", numArr[i]);
}
printf("\n");
char ch[10] = "kdriau93e";
qsort(ch, strlen(ch) / sizeof(char), sizeof(char), compareCh);
for (int i = 0; i < strlen(ch)/sizeof(char); i++)
{
printf("%c", ch[i]);
}
printf("\n");
char *s2[] = {"test", "char","sort","qsort","123"};
qsort(s2, sizeof(s2) / sizeof(char *), sizeof(char *), compareStr);
for (int i = 0; i < sizeof(s2)/sizeof(char*); i++)
{
printf("%s ", s2[i]);
}
printf("\n");
t_str s3[4] = { {90, "kang"},{20, "kim"},{35, "ahn"},{100, "jung"}};
qsort(s3,4, sizeof(t_str), compareStruct);
for (int i = 0; i < sizeof(s3)/sizeof(t_str); i++)
30 · Jerry
{
printf("[%d] %s ", s3[i].index, s3[i].name);
}
printf("\n");
printf("\n");
}
31 · Jerry
2020/06/08 09:32 http://blog.naver.com/iwckang/221993619182
정수 QSORT
기술
#include <stdio.h>
#include <stdlib.h>
#include <io.h>
#include <errno.h>
#include <dirent.h>
#include <sys/types.h>
#include <sys/stat.h>
int compareInt(const void *a, const void *b) // 오름차순 비교 함수 구현
{
int num1 = *(int *)a;
int num2 = *(int *)b;
if (num1 < num2) // a가 b보다 작을 때는 -1
return -1;
if (num1 > num2) // a가 b보다 클 때는 1
return 1;
return 0; // a와 b가 같을 때는 0 반환
}
void main()
{
setvbuf(stdout,NULL, _IONBF,0);
setvbuf(stderr,NULL, _IONBF,0);
32 · Jerry
int numArr[10] = { 1000, 400, 50, 55, 23, 17, 10, 330, 106, 900 };
qsort(numArr, sizeof(numArr) / sizeof(int), sizeof(int), compareInt);
for (int i = 0; i < 10; i++)
{
printf("%d ", numArr[i]);
}
printf("\n");
}
33 · Jerry
2020/06/08 09:31 http://blog.naver.com/iwckang/221993618405
다중 폴더 내에서 특정 파일을 찾는 함수
기술
C언어에서 기본으로 제공하지 않는 다중 폴더 내에서 특정 파일을 찾는 함수
//int dir_list_print(char *dirpath, char *name, char **find_path)
// dirpath : 찾고 싶은 폴더의 시작 위치
// name : 찾고자 하는 파일 (확장자 포함)
// *find_path : 경로를 포함한 파일명 (return)
#include <stdio.h>
#include <stdlib.h>
#include <io.h>
#include <errno.h>
#include <dirent.h>
#include <sys/types.h>
#include <sys/stat.h>
int dir_list_print(char *dirpath, char *name, char **find_path)
{
DIR * dir_info = NULL;
struct dirent *dir_entry = NULL;
struct stat buf;
int dir_mode_err;
char filepath[100];
dir_info = opendir(dirpath);
if (NULL == dir_info)
{
printf("Directory Open Error\n");
return -1;
34 · Jerry
}
while ( (dir_entry = readdir (dir_info)) != NULL)
{
//printf("%s\n", dir_entry->d_name);
if (strncmp(dir_entry->d_name, "..",2)==0 ||strncmp(dir_entry->d_name, ".",1)==0 )
{
continue;
}
sprintf(filepath, "%s%s", dirpath, dir_entry->d_name);
dir_mode_err = lstat(filepath, &buf);
if (dir_mode_err == -1)
{
puts("Dir mode error");
break;
}
if (S_ISDIR(buf.st_mode))
{
strcat (filepath, "/");
if (dir_list_print(filepath, name, find_path) == 1)
{
closedir (dir_info);
return 1;
}
}
else
{
if (S_ISREG(buf.st_mode))
{
if (strcmp(dir_entry->d_name, name) == 0)
{
//printf("Found path = %s, dirpath = %s, name = %s\n", *find_path, dirpath, dir_entry->d_name);
strcat ( *find_path, dirpath);
strcat ( *find_path, "/");
35 · Jerry
strcat ( *find_path, dir_entry->d_name);
return 1;
}
//printf("%s\n", dir_entry->d_name);
}
}
}
closedir(dir_info);
return 0;
}
void main()
{
setvbuf(stdout, NULL, _IONBF, 0);
setvbuf(stderr, NULL, _IONBF, 0);
char *find_filename;
find_filename = malloc(1024);
if (1 == dir_list_print("./", "objects.mk", &find_filename))
printf("Found = %s\n", find_filename);
FILE * fp;
fp = fopen ((char*)find_filename, "rt");
if (fp != NULL);
{
char t[1024];
fscanf(fp, "%s\n", t);
printf("%s\n", t);
}
fclose(fp);
free (find_filename);
}
36 · Jerry
2018/03/12 13:33 http://blog.naver.com/iwckang/221227084032
Q-Sort
기술
#include <stdio.h>
int sortbyarray(const void *a, const void *b){
if( (*(int*)a > 0) && (*(int*)b < 0) ) //한쪽이 양수일때만 1을 return 한다.
return 1;
else
return 0;
}
int main(){
int N;
printf("Enter number of element\n");
scanf("%d",&N);
printf("Enter elements of array\n");
int input[N];
for(int i = 0; i < N; i++)
scanf("%d",&input[i]);
qsort(input,N,sizeof(int),sortbyarray);
printf("output is ");
for(int i = 0; i < N; i++)
printf("%d ",input[i]);
37 · Jerry
return 0;
}
38 · Jerry