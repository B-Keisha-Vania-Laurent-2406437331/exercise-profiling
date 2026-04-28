## Performance Testing & Profiling Results

### Endpoint `/all-student`

**JMeter Test Plan (GUI & CLI):**
![Test Plan 1](assets/images/test_plan_1.png)
![Test Plan 1 CLI](assets/images/test_plan_1_cli.png)

**JMeter Results (Before vs After):**
* **Before:** Execution time (*elapsed time*) is around 38 seconds.
  ![Test Plan 1 Result](assets/images/test_plan_1_result.png)
* **After:** After optimization, the execution time dropped significantly to around 11 seconds.
  ![Test Plan 1 Result After](assets/images/test_plan_1_result_after.png)

**IntelliJ Profiler (CPU Time Comparison):**
* The `getAllStudentsWithCourses()` method was successfully optimized. CPU Time decreased from 2,045 ms to 864 ms (**57.8% faster**).
  ![Profiler Optimization All Student](assets/images/opt_all_student.png)

**Optimization Applied:**
- N+1 query problem: for every student, a separate query was made to `student_courses`, resulting in 2,000+ database queries.
- **Fix:** Replaced the entire loop with a single `studentCourseRepository.findAll()` call.
- JPA/Hibernate already handles the `student` and `course` relations inside the `StudentCourse` entity, so no manual mapping is needed.

### Endpoint `/all-student-name`

**JMeter Test Plan (GUI & CLI):**
![Test Plan 2](assets/images/test_plan_2.png)
![Test Plan 2 CLI](assets/images/test_plan_2_cli.png)

**JMeter Results (Before vs After):**
* **Before:** Execution time is around 100 to 200 ms.
  ![Test Plan 2 Result](assets/images/test_plan_2_result.png)
* **After:** Execution time became much more stable, around 11 to 110 ms.
  ![Test Plan 2 Result After](assets/images/test_plan_2_result_after.png)

**IntelliJ Profiler (CPU Time Comparison):**
* The `joinStudentNames()` method was successfully optimized. CPU Time decreased from 267 ms to 112 ms (**58.1% faster**).
  ![Profiler Optimization All Student Name](assets/images/opt_all_student_name.png)

**Optimization Applied:**
- String concatenation using `+=` inside a loop creates a new `String` object on every iteration, causing excessive memory allocation.
- **Fix:** Added a JPQL projection query `findAllStudentNames()` in `StudentRepository` to fetch only the `name` field instead of entire `Student` objects.
- **Fix:** Replaced `+=` loop with `String.join(", ", names)` which is far more memory-efficient.

### Endpoint `/highest-gpa`

**JMeter Test Plan (GUI & CLI):**
![Test Plan 3](assets/images/test_plan_3.png)
![Test Plan 3 CLI](assets/images/test_plan_3_cli.png)

**JMeter Results (Before vs After):**
* **Before:** Execution time is around 32 to 142 ms.
  ![Test Plan 3 Result](assets/images/test_plan_3_result.png)
* **After:** Execution time became faster, around 8 to 98 ms.
  ![Test Plan 3 Result After](assets/images/test_plan_3_result_after.png)

**IntelliJ Profiler (CPU Time Comparison):**
* The `findStudentWithHighestGpa()` method was successfully optimized. CPU Time decreased from 350 ms to 180 ms (**48.6% faster**).
  ![Profiler Optimization Highest GPA](assets/images/opt_highest_gpa.png)

**Optimization Applied:**
- All students were loaded into memory and iterated in Java to find the highest GPA, wasteful when the database can handle this directly.
- **Fix:** Delegated the sorting logic to the database using Spring Data JPA's derived query `findTopByOrderByGpaDesc()` in `StudentRepository`.
- Only a single row is returned from the database instead of fetching all students, reducing memory usage and processing time.

---

## Reflection

**1. What is the difference between the approach of performance testing with JMeter and profiling with IntelliJ Profiler in the context of optimizing application performance?**

JMeter does performance testing from the outside (black-box approach): it simulates many users accessing the endpoint at the same time and measures response time, throughput, and error rate. JMeter does not know what happens inside the code. IntelliJ Profiler, on the other hand, works from the inside (white-box approach): it records the actual code execution and shows the CPU time and total time per method, so we can know exactly which part of the code is the bottleneck.

**2. How does the profiling process help you in identifying and understanding the weak points in your application?**

Profiling shows a flame graph and a method list that indicate which methods consume the most CPU time. From here, we can immediately identify bottlenecks, such as the N+1 query problem in `getAllStudentsWithCourses` that repeatedly queries the database inside a loop, so we know exactly which part needs to be optimized.

**3. Do you think IntelliJ Profiler is effective in assisting you to analyze and identify bottlenecks in your application code?**

Yes, IntelliJ Profiler is very effective. The flame graph feature provides an intuitive visual of the call stack, while the method list with the CPU time column makes it easy to sort methods from the most expensive to the most efficient. Direct integration with the IDE also makes it easy to navigate from the profiling results straight to the source code.

**4. What are the main challenges you face when conducting performance testing and profiling, and how do you overcome these challenges?**

The main challenge is inconsistent results because the JIT compiler is not yet optimal on the first run. The solution is to do a warm-up by accessing the endpoint several times before taking the baseline measurement. Another challenge is separating the profiler's own overhead from the actual application performance; this is solved by using CPU Time instead of Total Time as the main metric.

**5. What are the main benefits you gain from using IntelliJ Profiler for profiling your application code?**

The main benefits are the ability to directly see the CPU time per method without manual instrumentation, the flame graph visualization that makes it easy to identify the largest call stack, and the IDE integration that allows direct navigation to the problematic code. The comparison view feature is also very helpful to verify that the optimizations made actually provide an improvement.

**6. How do you handle situations where the results from profiling with IntelliJ Profiler are not entirely consistent with findings from performance testing using JMeter?**

This difference is normal because JMeter measures end-to-end response time, including network latency and HTTP overhead, while IntelliJ Profiler only measures code execution on the server side. The approach is to use both tools together: JMeter to validate improvements from the user's perspective, and IntelliJ Profiler to identify and verify optimizations at the code level.

**7. What strategies do you implement in optimizing application code after analyzing results from performance testing and profiling? How do you ensure the changes you make do not affect the application's functionality?**

The strategies implemented are: (1) eliminating the N+1 query problem by using a single query directly to the repository, (2) using query projection to fetch only the needed data, and (3) delegating sorting/filtering to the database level. To ensure the functionality does not change, every change is verified by accessing the endpoint and comparing the output before and after optimization to make sure the returned data is identical.
