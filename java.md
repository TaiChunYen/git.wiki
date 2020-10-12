Welcome to the git wiki!

為何Java 的程式進入點是 public static void main(String[] args)?
它是靜態成員，因此 JVM 就可以在收集好命令列引數（Command line arguments）為一個字串陣列 args 後，以 HelloWorld.main(args) 來呼叫它。

