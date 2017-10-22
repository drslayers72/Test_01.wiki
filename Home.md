## 제목
여기는 본문

* 리스트 1
* 리스트 2

> 여기는 인용문

```
package ExinOut2;

import java.io.Closeable;
import java.io.FileOutputStream;
import java.io.OutputStream;

public class mainClass {

	public static void main(String[] args) {
		
		OutputStream os = null;
		
		try {
			os = new FileOutputStream("D:\\java 예제\\jaout.txt");
			String str = "오늘 밤은 좋지 않습니다";
			byte[] bs = str.getBytes();
			os.write(bs);
		} catch (Exception e) {
			System.out.println(e.getMessage());
		}
		finally {
			try {
				if(os != null) os.close(); 
			} catch (Exception e2) {
				System.out.println(e2.getMessage());
			}
		}

	}

}

```