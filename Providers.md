# Providers   
### Provider
- Nest의 핵심 concept
- provider main idea : 의존성으로 주입됨   
- provider는 module에서 선언된 클래스임    

객체는 서로 다양한 관계를 맺고 있고, 객체의 인스턴스를 연결하는 기능은 Nest의 런타임에 위임
controller는 http request를 다루고, 더 복잡한 일을 provider에게 위임한다.



### Services
- 데이터 저장 및 검색 담당, controller에 의해 사용되도록 설계됨   

@Injectable() decorator 사용  
-> CatsService가 Nest Ioc container에 의해 관리되는 클래스임을 선언하는 metadata를 붙여주는 것
(추가내용 Ioc)   

service 클래스가 생겼으니 controller에서 사용 가능 
```javascript
@Controller('cats') {
export class CatsController {
    constructor(private catsService: CatsService) {}
  }
}
```  
CatsService는 클래스의 contructor를 통해서 주입된다.    
private syntax 사용 -> 동일한 위치에서 catsService 멤버로 즉시 선언하고 초기화 가능   


### Dependency injection  
[이해를 위한 Dependency injection article](https://angular.io/guide/dependency-injection)    

- 타입으로 의존성 쉽게 관리가능
- controller의 constructor로 주입 
```javascript
constructor(private catsService: CatsService) {}
```


### Scopes

### Custom providers

### Optional providers
: 필수로 해결하지 않아도되는 의존성
- 인스턴스에서, 클래스가 configuration object에 의존할 수 있지만 아무것도 전달되지 않으면, default value사용해야함   

이런 경우에 의존성은 -> optional   
이유 -> configuration provider가 없으면 에러 발생하지 않음   

optional로 사용하는 방법 -> constructor에 `@Optional()` decorator 추가
```javascript
import {Injectable, Optional, Inject} from '@nestjs/common';

@Injectable()
export class HttpService<T>{
  constructor(@Optional() @Inject('HTTP OPTIONS') private http Client: T) {}
} 
```
위의 예제는 custom token 포함하는 custom provider -> token과 연관된 custom provider    
(*추가자료 예정)  

</br> 

### Property-based injection  
top-level 클래스가 하나 혹은 다수의 provider에 의존할 때   
subclass들의 constructor에서 super()를 호출해서 위로 전달하는 것은 지루함
이것을 피하기 위해서    
-> property level에서 `@Inject()` decorator 사용함

```javascript
import {Injectable, Inject} from '@nestjs/common';

@Injectable()
export class HttpService<T> {
  @Inject('HTTP_OPTIONS') // property-based injection
  private readonly httpClient: T; 
}
```
* 해당 클래스가 다른 provider로 extend 하지않으면 constructor-based injection이 더 낫다.   


### Provider registration
provider 등록이 필요 -> module file (app.module.ts)에 작성    
@Module() decorator의 providers에 배열로 추가

provider -> CatService
service consumer -> CatsController   

```javascript
// app.module.ts

@Module({
  constrollers: [CatsController],
  providers: [CatService].
})
```


