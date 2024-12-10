### **1. Functional Description (10 pts)**  
The function `average` calculates the average of the first `k` elements of an integer array `list`. It ensures that if `k` is greater than the array's length, it only considers the available elements. The function handles cases where `k` is zero or the array is empty by returning `0`. Key operations include summing up to `k` or fewer elements and dividing the total by the number of elements considered.

---

### **2. Functional Test Cases (10 pts)**  
Functional test cases should validate that the function behaves as expected for various valid inputs.  

| **Test Case** | **Input** | **Expected Output** |
|---------------|-----------|---------------------|
| Case 1: `k` is less than the array length | `k=2, list=[10, 20, 30]` | `15` |
| Case 2: `k` equals the array length | `k=3, list=[10, 20, 30]` | `20` |
| Case 3: `k` is greater than the array length | `k=5, list=[10, 20, 30]` | `20` |
| Case 4: Empty array | `k=2, list=[]` | `0` |
| Case 5: `k` is zero | `k=0, list=[10, 20, 30]` | `0` |

---

### **3. Partitions and Partition Test Cases (10 pts)**  
#### Partitions:
- **Partition 1**: `k = 0`  
- **Partition 2**: `k > 0`, but `k ≤ list.length`  
- **Partition 3**: `k > list.length`  
- **Partition 4**: Empty array  
- **Partition 5**: Array with negative numbers  

| **Partition** | **Input** | **Expected Output** |
|---------------|-----------|---------------------|
| Partition 1   | `k=0, list=[10, 20, 30]` | `0` |
| Partition 2   | `k=2, list=[10, 20, 30]` | `15` |
| Partition 3   | `k=5, list=[10, 20, 30]` | `20` |
| Partition 4   | `k=2, list=[]` | `0` |
| Partition 5   | `k=3, list=[-10, -20, -30]` | `-20` |

---

### **4. Boundary Value Test Cases (10 pts)**  
Boundary value testing ensures edge cases are handled correctly.  

| **Boundary Condition**       | **Input**            | **Expected Output** |
|-------------------------------|----------------------|---------------------|
| Minimum valid `k`             | `k=1, list=[10]`    | `10`               |
| `k` equals array length       | `k=3, list=[10,20,30]` | `20`              |
| `k` greater than array length | `k=4, list=[10,20]` | `15`               |
| Empty array                   | `k=1, list=[]`      | `0`                |

---

### **5. Implementation and Test Cases in JUnit (10 pts)**  
Here’s the implementation of the `average` function and JUnit test cases:

#### **Average.java**  
```java
public class Average {
    public int average(int k, int[] list) {
        int average = 0;
        int n = Math.min(k, list.length);
        if (n > 0) {
            for (int i = 0; i < n; i++) {
                average += list[i];
            }
            average = average / n;
        }
        return average;
    }
}
```

#### **AverageTest.java**  
```java
import org.junit.Test;
import static org.junit.Assert.*;

public class AverageTest {
    @Test
    public void testAverageBasicCases() {
        Average avg = new Average();
        assertEquals(15, avg.average(2, new int[]{10, 20, 30}));
        assertEquals(20, avg.average(3, new int[]{10, 20, 30}));
        assertEquals(20, avg.average(5, new int[]{10, 20, 30}));
        assertEquals(0, avg.average(2, new int[]{}));
        assertEquals(0, avg.average(0, new int[]{10, 20, 30}));
    }
    
    @Test
    public void testAverageBoundaryCases() {
        Average avg = new Average();
        assertEquals(10, avg.average(1, new int[]{10}));
        assertEquals(20, avg.average(3, new int[]{10, 20, 30}));
        assertEquals(15, avg.average(4, new int[]{10, 20}));
        assertEquals(0, avg.average(1, new int[]{}));
    }
    
    @Test
    public void testAverageWithNegativeNumbers() {
        Average avg = new Average();
        assertEquals(-20, avg.average(3, new int[]{-10, -20, -30}));
    }
}
```

---

### **6. Failures, Fixes, and Analysis (25 pts)**  
- **Injected Fault**: Change `int i = 0` to `int i = 1`.  
- **Test Outcome**: Test case `testAverageBasicCases` failed for input `(2, [10, 20, 30])`. Expected `15`, got `20`.  
- **Analysis**: The loop skips the first element due to incorrect initialization.  
- **Fix**: Revert `int i = 1` to `int i = 0`.

---

### **7. Code Coverage Analysis (25 pts)**  
![image](https://github.com/user-attachments/assets/6cd29773-d9b5-4462-9d97-780dda04f221)
