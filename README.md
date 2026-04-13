# backend-for-non-backend-devs

생각의 흐름 노트

-> 서버란? 클라 서버란 무엇이 다른가? 

-> IPC 측면 -> 서버는 열면(listen)을 하면 OS랑 어떻게 소통하는가?(Socket)

-> 백그라운드 테스크란 무엇일까?

-> 겉으로 많이 추상화된 것 같지만 결론은 process state & scheduling을 탈 수 밖에 없음 -> 내부에는 fetch decode excute cycle

-> aysnc, sync 차이 걍 pcb 가지고 임시 저장한다는 차이 아님? process 다 돌때 다음 스케줄링사 sync 속 stack 없을 시 남아있는 작업들 pcb에서 보고 다시 stack에 넣는건가?

-> 그러면 이 task queue들 중에 우선순위가 있을거고(ex: macro task queue, mircro task queue), 더 복잡해진다면 우선순위 큐 쓴다는건가? -> 시간 복잡도는 찾을때 O(1) + O(1)이고 넣을때 마다 O(N)이 걸리겠지만 백그라운드이기에 굳이 비즈니스 임팩트가 적어 단순하게 우선순위 큐가 나은건가?

-> 그래서 비동기가 성능에 안 좋다는 건가? 계속 임시로 메모리를 잡아먹어서?
