## **오늘 구현한 것**
오늘은 많이 쉬었다. 구조체 변수만 약간 수정했다.  
원래 info에 forks만 구현해놓고 나중에 eating 함수 돌아갈 때 philo가  
알아서 자기 왼쪽 오른쪽 forks[?]를 찾는 식으로 구현해놨었는데,  
philo 구조체에 left_fork, right_fork 변수를 추가하고  
처음에 init할 때 각 philo에 맞는 forks[?]를 지정해줬다.  

## **ToDo**  
~~pthread 함수 파악~~  
~~입력 파싱 및 에러 처리~~  
철학자 사망 확인 && 스케쥴 && 철학자 밥 먹이기 함수 구현
