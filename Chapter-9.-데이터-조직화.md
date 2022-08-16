### 9.1 변수 쪼개기
- 하나의 변수는 하나의 역할만을 수행하게 하자.
- 이미 몸에 배어있는 부분인것 같아, 크게 눈여겨 보지 않음
- 매개변수 값은 절대 수정하지 말자! `const plus = (a) => a++` 

### 9.2 필드 이름 바꾸기
```javascript


const organization = {
    title: '애크미 구스베리',
    country: 'GB',
    get name(){
        return this.title;
    }
    set name(value){
        return this.title = value;
    }
}

console.log(organization.name);

```
- 객체에 getter, setter를 넣는걸로 충분하지 않나?

### 9.3 파생 변수를 질의 함수로 바꾸기
- 간단히 계산할 수 있는 로직은 굳이 변수(property)로 관리하지 말자!

### 9.4 참조를 값으로 바꾸기
- 참조를 다루는 경우 -> mutable
- 값으로 다루는 경우 -> immutable
- setter가 항상 새로운 객체를 반환하도록 로직을 수정하면 된다.
```javascript
const person  = {
    _telephoneNumber:{
        _areaCode: '+81',
        _number: '010-2007-8476',

    },
    get officeAreaCode(){
        return this._telephoneNumber._areaCode;
    },
    set officeAreaCode(value){
        this._telephoneNumber = {...this._telephoneNumber, _areaCode: value};
    }
}
```

### 9.5 값을 참조로 바꾸기
..? 아직 언제 활용될수 있는지 잘 모르겠음. 

### 9.6 매직 리터럴 바꾸기
- 매직넘버 없애기 운동 실천중

