## 개요

저희는 처음에 좌석 예약을 개발하면서 단순하게 Primary Key(PK)만으로 동시성 문제를 해결하려고 했습니다. 하지만 동시성 테스트를 하면서 저희가 생각하지 못한 부분들이 발견되었고, 다른 동시성을 제어하는 여러 방식들을 찾아보고 테스트 해보면서 각각의 장단점과 성능 비교를 진행해 보았습니다.

## 예약 프로세스

저희의 예약 방식은 먼저 선예약 좌석을 선점하고 결제 이후에 예약을 확정하는 방식입니다. 

( KTX나 SRT처럼 먼저 좌석을 선택하면 5분간 해당 좌석을 선점하고, 이후 결제시간안에 결제하면 예약이 완료되는 방식입니다. )


선예약 좌석은`show_id`와 `seat_id`로 이루어져 있는데요.

여기서 show는 한 공연상품의 시간별 객체입니다.

예를 들어 캣츠라는 공연이 24/01/01~24/01/02 까지 매일 오후 2시, 5시에 있다면

<p>[Show]</p>

show_id | product_id | date
-- | -- | --
1 | 1 | 2024-01-01 14:00:00
2 | 1 | 2024-01-01 17:00:00
3 | 1 | 2024-01-02 14:00:00
4 | 1 | 2024-01-02 17:00:00

위의 표처럼 4개의 <code>show_id</code>를 갖습니다.


<p>[PreReservedSeats]</p>

show_id | seat_id | date
-- | -- | --
1 | 1 | 2023-12-01 14:00:00
1 | 2 | 2023-12-01 14:00:00


<p>그리고 <code>23/01/01 오후 2시</code> 캣츠 공연의 좌석 <code>1</code> ,<code>2</code>를 예약하면 위와 같이 PreReservedSeats에 추가됩니다. 이렇게 <code>show_id</code>와 <code>seat_id</code>를 통해서 에약가능한 좌석 유무를 판단합니다.</p>

<p>[ReservedSeats]</p>

show_id | seat_id | date
-- | -- | --
1 | 1 | 2023-12-01 14:00:00
1 | 2 | 2023-12-01 14:00:00


<p>결제가 완료되면 ReservedSeats에 같은 데이터가 추가되고 PreReservedSeats의 데이터는 지워집니다.</p>
<p>이렇게 예약 좌석 테이블을 분리한 이유는 PreReservedSeats의 데이터는 결제 시간이 지나면 지워서 선점권을 없애주어야 했기 때문입니다.</p>
<p>이러한 프로세스를 가지고 저희는 100명의 사용자가 동시에 선좌석 예약하는 부분을 테스트 해보았습니다.</p>


<br/>
선좌석 예약 코드

```java
/**
 *선예약좌석 등록하기
*/
public void registerPreReservedSeat(Long showId, List<Long> seatIds, String userId) {
	 // 1. 예약 가능 여부 조회 (예약좌석과 선예약 좌석 체크)	
   if (reservedSeatService.existsReservedSeat(showId, seatIds)
      || preReservedSeatRepository.existsByShowIdAndSeatIdIn(showId, seatIds)) {
      throw new BaseException(BaseStatus.EXIST_RESERVED_SEAT);
   }
   
   // 2. 선예약 좌석 등록
   List<PreReservedSeat> preReservedSeats = seatIds.stream().map(seatId ->
      PreReservedSeat.builder()
         .showId(showId)
         .seatId(seatId)
         .userId(userId)
         .time(LocalDateTime.now())
         .build()
   ).collect(Collectors.toList());
   preReservedSeatRepository.saveAll(preReservedSeats);
}
```

테스트 코드

```java
@Test
@DisplayName("100명이 동시에 같은 좌석을 예약하려 했을 경우")
@Transactional
void preRegisterReservationMultiTest() throws Exception {

   //Given
   Long showId = 2L;
   List<Long> seatIds = List.of(1L, 2L, 3L);

   final int people = 100;

   //쓰레드 풀 생성
   ExecutorService executorService = Executors.newFixedThreadPool(people);
   CountDownLatch countDownLatch = new CountDownLatch(people);

   long startTime = System.nanoTime();

   for (int i = 1; i <= people; i++) {

      LocalTime ThreadStartTime = LocalTime.now();
      System.out.println(
         "Thread: " + Thread.currentThread().getName() + ", call idx: " + i + ", startTime: " + ThreadStartTime);

      int finalI = i;

      //쓰레드 실행
      executorService.execute(() -> {
         try {
            System.out.println("예약자:" + finalI);
            //선 예약 좌석 등록
            preReservedSeatService.registerPreReservedSeat(showId, seatIds, String.valueOf(finalI));
         } catch (Exception e) {
            e.printStackTrace();
         } finally {
            countDownLatch.countDown();
         }

      });

   }

   countDownLatch.await();

   //선예약 테이블에 저장되었나 조회
   Boolean result = preReservedSeatRepository.existsByShowIdAndSeatIdIn(showId, seatIds);

   //저장 결과가 있으면  성공
assertThat(result).isEqualTo(true);

   long endTime = System.nanoTime();
   long timeElapsed = endTime - startTime;
   System.out.println("nano seconds :" + timeElapsed);
   System.out.println("milli seconds: " + timeElapsed / 1000000);
   System.out.println("seconds : " + (double) timeElapsed / 1_000_000_000);

}
```


<br/>

## 복합 PK를 통한 동시성 제어

저희는 처음 단순하게 `show_id` 와 `seat_id` 를 복합 PK키로서 갖고 있으면 DB단의 `Insert Intention Locks`를 통해서 데이터가 중복될 일이 없기 때문에, 동시에 요청이 들어와도 하나의 요청만 처리될 것을 기대했습니다.

당연히 데이터는 하나만 들어갔고 예상대로 처리되었다고 생각했는데…

테스트 코드의 로그를 봐보니 저희가 생각한 것과 조금 다른 양상을 보여주었습니다.

![image](https://github.com/f-lab-edu/at_ticket/assets/72437309/11b6bc3d-ea51-4df8-a794-548ffe34b2dd)

`선좌석 예약 코드 1번`의 예약 가능 여부 조회 부분에서 99개가 걸러질 줄 알았지만.. 85개만 걸러졌습니다.

그리고 이러한 로그가 찍혀있었습니다.

![image](https://github.com/f-lab-edu/at_ticket/assets/72437309/dedb32bf-7f6c-458e-bc2d-7bb2b8ed79d6)

이러한 동작은 처음 100개의 스레드가 예약 가능여부를 조회 했을때 15개의 스레드는 조회시에 데이터가 없었기 때문에 `선좌석 예약 코드 2번`의 좌석을 등록하는 코드로 넘어간 것입니다.

결과는 뭐 어떻게 보면 원하는 대로 동작하는 하지만 결국 저희가 원한 방식과 조금은 달랐기에 다른 방법들을 찾아보았습니다.

크게 3가지 방식을 생각해보았습니다.

1. DB 비관적 락
2. 카프카
3. 레디스 분산 락

## DB 비관적락을 통한 동시성 제어

첫번째로 생각한 것은 조회할때 X-lock을 걸어 조회할 때 동시성을 제어하는 부분입니다.

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
Boolean existsByShowIdAndSeatIdIn(Long showId, List<Long> seatId);
```

이런식으로 `@Lock` annotation을 통해 간단히 구현할 수 있습니다.

![image](https://github.com/f-lab-edu/at_ticket/assets/72437309/daffaa06-b348-4bee-a15a-9ed84c81930a)

하지만 다른 스레드들과 서로 락이 풀리기를 기다리는 데드락이 발생했습니다.

## 카프카를 통한 동시성 제어

두번째로 생각한 것은 카프카로 동시성을 제어하는 것입니다.

카프카는 하나의 파티션에 대한 메세지들은 하나의 컨슈머를 통해 순차적으로 처리가 되기 때문에 따로 Lock을 걸지 않아도 원자성을 보장할 수 있습니다.

카프카로 진행한 결과 하나의 요청만 처리되고 나머지 99개 요청들에 대해서는  `1번 로직` 예약 가능 여부를 조회하는 부분에서 모두 exception이 잘 떨어지는 것을 확인할 수 있었습니다.

## 레디스 분산락을 통한 동시성 제어

마지막으로 레디스 분산락으로 동시성 제어를 진행했습니다.

락에 대한 정보를 레디스 캐시에 저장함으로써 동시성을 제어하는 방법입니다.

![image](https://github.com/f-lab-edu/at_ticket/assets/72437309/923bff22-25d4-4f9d-b322-18ae16fb16f3)

레디스 방식도 하나의 요청만 처리되고 나머지 요청들에 대해서는 `1번 로직` 예약 가능 여부를 조회하는 부분에서 exception이 떨어지는 것을 확인할 수 있었습니다.

이 방식은 서로 다른 서버에서 원자성을 보장할 때 쓰는 방법으로, 성능이 다른 방법들에 비해 많이 느렸습니다.

저희처럼 단일 서버 구성에서는 별로 얻을 수 있는 이점이 크지 않다고 생각이 들었습니다.

<h2>정리</h2>
<p>지금까지 살펴본 방식들의 성능과 특징을 정리해보자면 아래와 같습니다.</p>

  | 소요 시간 | 특징
-- | -- | --
PK | 0.39초 | 조회 동시성 제어 실패
비관적 락 | 0.37초 | 데드락 발생
카프카 | 0.43초 | 조회 동시성 제어 성공
레디스 분산 락 | 0.89초 | 조회 동시성 제어 성공


<p>저희는 다른 방식들보다 성능적으로 크게 뒤쳐지지 않지만, 안정적으로 예약 유무 조회에 대한 동시성을 잘 제어해주는 카프카가 저희 예약 API에 적합하다는 생각이 들었습니다.</p>
<p>그리고 원자성이 보장되지 않아도 되는 요청들에 대해서는 다른 컨슈머들로 처리하도록 설계할 수 있기 때문에 추후 서버를 다중화함에 있어서도 유리한 부분인 것 같습니다.</p>