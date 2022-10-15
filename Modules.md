## Module
- `@Module()` decorator 로 작성된 클래스
- `@Module()` decorator는 Nest가 application 구조를 구성하는 데 사용하는 metadata 제공.   


- root module 있음.   



## Shared modules
- 모듈은 default로 singleton이다 -> 다른 모듈 사이에서 provider의 같은 instance를 사용할 수 있다
- 모든 모듈은 자동으로 공유되고, 생성 후에 어떤 곳에서든 사용 가능   
 : module 파일에 exports로 provider를 추가해줘야함   
```javascript
//cats.module.ts

@Module({
  exports : [CatsService]
})
```
이렇게 해주면 어떤 모듈에서든지 `CatsModule`을 import해서 `CatsService` provider에 접근 가능   

## Module re-exporting
- import한 모듈을 re-export 할 수 있음   
```javascript
@Module({
  imports: [CommonModule],
  exports: [CommonModule],
})
export class CoreModule {}

```   

## Dependency injection
- 모듈 클래스는 provider를 주입할 수 있다.
- 모듈을 provider로 주입할 수 없다 (circular dependency때문)
```javascript
// cats.module.ts
@Module({
  controllers: [CatsController],
  providers: [CatsService],
})
export class CatsModule {
  constructor(private catsService: CatsService) {}
}
```

## Global modules
- Nest는 **provider**를 **module scope**에 캡슐화함
- 먼저 캡슐화한 모듈을 import해야 모듈의 provider 사용 가능    
- provider들을 전역으로 사용을 원한다면, 모듈에 `@Global()` decorator 추가 -> global-scoped로   
- @Global()로 선언하고나면 사용할 때 import 안해도됨
```javascript
// cats.module.ts
@Global()
@Module({

})
export class CatsModule {}
```   

## Dynamic modules
- customizable modules
