**constructor based** dependency injection는 클래스로 instance를 주입한다

## DI fundamentals
의존성 주입 -> [inversion of control (IoC)](https://en.wikipedia.org/wiki/Inversion_of_control) technique   
의존성의 인스턴스화를 ioc container에 위임하는 것    

1. `@Injectable()` decorator로 `CatsService`를 provider로 정의한다.   
```javascript
// cats.service.ts
@Injectable()
export class CatsService {
  private readonly cats: Cat[] = [];
  
  findAll(): Cat[] {
    return this.cats;
  }
}
```    
2. provider를 controller 클래스에 주입하도록 한다.   
```javascript
// cats.controller.ts
@Controller('cats')
export class CatsController {
  constructor(private catsService: CatsService) { // 생성자로 주입되는 CatsService
  }
}
``` 
3. provider를 ioc container에 등록한다. 
```javascript
// app.module.ts
@Module({
  controllers: [CatsController],
  providers: [CatsService], 
})
export class AppModule {}
``` 
-> process 정리
1. `cats.service.ts`에 Nest IoC container에 의해 관리되는 `CatsService` 클래스 정의.   
2. `cats.controller.ts`에 CatsController는 생성자로 주입되는 `CatsService` 의존성을 선언
3. `app.module.ts`에서 token CatsService 와 클래스 CatsService가 협력하게한다. (-> '등록'이라고 부름)   

-> CatsController를 인스턴스화할 때, 모든 의존성을 찾는다. CatsService 의존성을 찾으면   
등록하는 단계마다 CatsService 클래스를 반환하는 CatsService 토큰에 대한 조회를 한다   
Nest는 CatsService의 인스턴스를 만들고 캐시한 후 반환하거나 이미 캐시된 경우 기존 인스턴스를 반환   
(이 설명은 매우 요약되었지만 요점은  개발자가 이러한 복잡한 종속성 그래프를 관리해야 하는 것을 완화한다.    

## Standard providers  

## Custom providers   

## Value providers
`useValue`  
- constant value 주입할 때 유용함
- Nest container에 외부 라이브러리를 넣을 때 
- mock 객체로 진짜 구현을 대체할 때    
예시로 mock CatsService를 사용   
```javascript
const mockCatsService = {
// mock implementation
}

@Module({
  imports: [CatsModule],
  providers: [
    {
      provide: CatsService,
      useValue: mockCatsService,
    }
  ]
})
```   

## Non-class-based provider tokens
   

## Class providers
`useClass `   