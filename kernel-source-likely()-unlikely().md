[http://songhl1.tistory.com/entry/Linux-Macro-likely-and-unlikely](http://songhl1.tistory.com/entry/Linux-Macro-likely-and-unlikely)
---------------------------------

GCC 3.0 이상부터 추가된 macro
#define likely(x)   __builtin_expect(!!(x), 1)
#define unlikely(x) __builtin_expect(!!(x), 0)

목적은 branch prediction을 통해서 성능 향상
pipeline 실행중 branch instruction의 경우 어떤 instruction이 next로 사용될지 모르기 때문에 pipeline 기법의 효율이 떨어진다
branch instruction이 많을 수록 pipeling 성능 저하 유발

GCC 3.0에서 위의 두 macros 추가하여 성능 저하를 줄이는데, 
likely: if (likely(..)) 구문이 실행될 가능성이 높다고 컴파일러에게 말해주는 것이다. unlikely의 경우는 당연히 반대
branch prediction 을 해주어서 성능향상이 목적

---------------------------------

http://kerneltrap.org/node/4705
위 사이트에 어셈블리로 차이점을 설명해 놓았다.
