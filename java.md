Welcome to the git wiki!

為何Java 的程式進入點是 public static void main(String[] args)?
它是靜態成員，因此 JVM 就可以在收集好命令列引數（Command line arguments）為一個字串陣列 args 後，以 HelloWorld.main(args) 來呼叫它。

static:
相對於 instance method/variable 需要 new 才會有實體物件, 靜態不需要 new 就有, 但也表示總共只有一個實體。
static 不能 call instance, 反之可以

eclipse:  
eclipse getter setter:對參數自動生成get和set function。右鍵選擇Source -> Generate Getters and Setters

Java8:  
stream  

declare logger:  
private static final Logger S_LOGGER  
Why:  
private - so that no other class can hijack your logger  
static - so there is only one logger instance per class, also avoiding attempts to serialize loggers  
final - no need to change the logger over the lifetime of the class  




