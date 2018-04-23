Welcome to the HW_07_CH10_1 wiki!

package hw_07_ch10_1;
import java.io.*;
import java.util.*;

public class HW_07_CH10_1 {

    public static void main(String[] args) throws IOException{
        BufferedReader a = new BufferedReader (new InputStreamReader(System.in));
        int year,month,day;
        
        String date;
        boolean flag;
        
        System.out.println("請輸入所要的格式:(1)YYYY/MM/DD，(2)MM/DD/YYYY");
        Scanner b = new Scanner(System.in);
        int mode = b.nextInt();
        if(mode==1){
            System.out.println("請輸入日期:");
            do{
                flag=true;
                date = a.readLine();
                if(!date.matches("[0-9]{4}/[0-9]{2}/[0-9]{2}")){
                    System.out.println("請輸入正確的日期");
                    flag = false;
                }
            }while(!flag);
            System.out.println("您輸入的日期為:"+date.substring(0,4)+"年"+date.substring(5,7)+"月"+date.substring(8,10)+"日");
        }
        else if(mode==2){
            System.out.println("請輸入日期:");
            do{
                flag=true;
                date = a.readLine();
                if(!date.matches("[0-9]{2}/[0-9]{2}/[0-9]{4}")){
                    System.out.println("請輸入正確的日期格式:");
                    flag = false;
                }
            }while(!flag);
            System.out.println("您輸入的日期為:"+date.substring(6,10)+"年"+date.substring(0,2)+"月"+date.substring(3,5)+"日");
       }
    }
    
}