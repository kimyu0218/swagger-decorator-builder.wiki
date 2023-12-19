## 누구를 위한 Swagger인가

Swagger는 API 문서를 간편하게 작성하도록 돕지만, 너무 많은 데코레이터들은 코드의 가독성을 해친다. FE분을 위해 작성한 Swagger 데코레이터들이 막상 본인의 코드를 망치는 아이러니한 상황인 것이다. 😂

그렇다고 Swagger 데코레이터를 제거해버리면 별도의 문서화 작업이 필요하고, FE분들과 사이도 원만하지 못하게(?) 된다. 내가 작성한 비즈니스 로직을 어지럽히지 않으면서 Swagger 데코레이터를 작성할 방법이 없을까 고민하다가 ⭐**커스텀 데코레이터**⭐를 만들기로 결정했다.

<br>

## 코드 중복을 최소화한 데코레이터

커스텀 데코레이터는 nest 공식 문서를 참고하여 간단하게 만들 수 있다. 하지만 데코레이터마다 `applyDecorators()`의 파라미터로 데코레이터를 넘겨주면 컨트롤러만 깔끔해졌을 뿐, 데코레이터 코드가 복잡해진다.

즉, 하나의 데코레이터마다 아래와 같은 코드가 필요하다. 🤯 ~~(일종의 폭탄 돌리기, 돌려막기)~~
```ts
return applyDecorators(
  ApiOperation(...),
  ApiParam(...),
  ApiBody(...),
  ApiBadRequestResponse(...),
  ApiUnauthorizedResponse(...),
  ApiForbiddenResponse(...),
  ApiInternalServerErrorResponse(...),
);
```

**데코레이터마다 중복되는 코드를 줄일 방법은 없을까?** 🤔 

코드 중복을 줄이기 위해서는 **기본적인 `@ApiResponse()`들을 ⭐자동으로⭐ 만들어주면 된다.** 대부분의 요청은 200, 401, 403, 404, 500 응답을 보내기 때문이다. ~~(프로젝트 경험이 거의 없다는 점을 고려부탁드립니다. 내 말이 틀렸을 수도,, 내가 무지했을 수도,,)~~

```
ex. UPDATE /cats/:id

- 200 : id에 해당하는 고양이 수정 완료
- 401 : 인증받지 않은 사용자
- 403 : 권한이 없는 사용자
- 404 : id에 해당하는 고양이가 존재하지 않음
- 500 : 서버 에러
```

<br>

## 빌더 패턴을 사용한 이유

그렇다면 왜 하필 빌더 패턴을 사용했을까? 

앞서 말했듯이 코드 중복을 최소화하기 위해 기본적인 `@ApiResponse()`들을 자동으로 만들어줬다. 하지만 API별로 자동으로 만들어준 데코레이터가 필요 없을 수도 있고, 다른 응답 데코레이터가 추가적으로 필요할 수도 있다.

기본 데코레이터의 수정을 허용하기 위해 빌더 패턴을 적용했다. 빌더 패턴을 적용함으로써 `build()`가 나오기 전까지 계속해서 데코레이터를 수정할 수 있다. 😎

```ts
  /**
   * Add Api Response
   * @param {ResponseCode} code - Http Response Code
   * @param {string} description - Description of the Api Response
   * @returns {SwaggerDecoratorBuilder}
   */
  add(code: ResponseCode, description: string): SwaggerDecoratorBuilder {
    this.response.set(code, this.makeResponse(code, description));
    return this;
  }

  /**
   * Remove Api Response
   * @param {ResponseCode} code - Http Response Code
   * @returns {SwaggerDecoratorBuilder}
   */
  remove(code: ResponseCode): SwaggerDecoratorBuilder {
    this.response.delete(code);
    return this;
  }

  /**
   * Return Custom Decorator
   */
  build() {
    const decorators: MethodDecorator[] = [this.operation];
    if (this.param) {
      decorators.push(this.param);
    }
    if (this.body) {
      decorators.push(this.body);
    }
    this.response.forEach((apiResponse: MethodDecorator) => {
      decorators.push(apiResponse);
    });
    return applyDecorators(...decorators);
  }
```
