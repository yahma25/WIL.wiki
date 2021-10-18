---
date: '2021-11-10'
title: 'Higher Order Component'
categories: ['React']
summary: 'Higher Order Component에 대해 살펴본다.'
featuredImgUrl: ...
featuredImgAlt: Thumbnail that is a higher order component
---

# 하이어오더 컴포넌트 (Higher Order Component, 이하 HOC)

아규먼트(argument)로서 컴포넌트를 받고 새로운 컴포넌트를 반환하는 [순수 함수](https://en.wikipedia.org/wiki/Pure_function)다.

`React.forwardRef`의 `ref`를 전달하여 가져와서 사용할 수 있다.

정적 메서드(static method)를 복사하지 않는다.

> 직접 복사 작업을 해주어야 한다. [hoist-non-react-statics](https://github.com/mridgway/hoist-non-react-statics) 사용하여 편리하게 복사 가능

[횡단 관심사(Cross-Cutting Concerns)](https://ko.wikipedia.org/wiki/%ED%9A%A1%EB%8B%A8_%EA%B4%80%EC%8B%AC%EC%82%AC) 문제를 해결하기 위한 적합한 패턴이다.
