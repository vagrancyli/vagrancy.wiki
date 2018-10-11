Welcome to the vagrancy wiki!
package Work;

import java.util.Scanner;

public class Three {
	public static void main(String[] args) {
		Scanner input=new Scanner(System.in);
		int count=0;
		int classnum=3;
		int people=4;
		int score=0;
		int sum=0;
		for(int i=0;i<classnum;i++){
			sum=0;								//	成绩总和归0
			System.out.println("请输入第"+(i+1)+"个班级的成绩");
			//循环录入学员成绩
			for (int j=0;j<people;j++){
				System.out.print("第"+(j+1)+"个学员的成绩");
				score=input.nextInt();
				sum=sum+score;				//	成绩累加
				if(score<85){				// 	判断		成绩小于85，跳出本轮循环
					continue;
				}
				count++;
			}
			System.out.print("");
		}	
	}

}
