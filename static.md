static的成員和方法都隸屬於class  
同class創建的不同object共用相同的static  

static方法內不能出現非static的成員和方法，但可以創建object，用object呼叫非static的成員和方法。  

static區塊內的程式可以在位元碼載入後立刻執行  
EX:  
class Ball {  
    static {  
        System.out.println("位元碼載入後就會被執行");  
    }  
}  
功能:  
1.對static參數進行較複雜的初始化  
2.try-catch確認static參數有無設定上的問題  
3.單純print文字  

class:御坂製造說明書  
object:製造出的御坂個體  
static:御坂網路  