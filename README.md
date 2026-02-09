# oddball-code-challenge-repo-1770660352006-sampson-test

# Coding Challenge

## Problem Description
Hello Bryce, for the test position you are applying for, we have designed this coding challenge suitable for your skills at a junior level. The goal is to assess your ability to work with Angular and Java in a testing context.

## Requirements
1. Create a simple Angular application that fetches data from a Java backend.
2. Implement unit tests for both the Angular components and the Java services.
3. Ensure that the application displays data correctly and handles errors gracefully.
4. Write tests that cover both positive and negative scenarios.

## Technical Specifications  
- Angular version: 12 or later
- Java version: 11 or later
- Use of any testing framework is allowed (e.g., Jasmine for Angular, JUnit for Java)
- You have 90 minutes to complete the challenge.

## Starter Files

### File 1: app.component.ts
```typescript
import { Component, OnInit } from '@angular/core';
import { DataService } from './data.service';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  data: any[] = [];
  errorMessage: string = '';

  constructor(private dataService: DataService) {}

  ngOnInit() {
    this.dataService.fetchData().subscribe(
      (response) => {
        this.data = response;
      },
      (error) => {
        this.errorMessage = 'Failed to load data';
      }
    );
  }
}
```

### File 2: data.service.ts  
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class DataService {
  private apiUrl: string = 'http://localhost:8080/api/data';

  constructor(private http: HttpClient) {}

  fetchData(): Observable<any[]> {
    return this.http.get<any[]>(this.apiUrl);
  }
}
```

### File 3: DataController.java
```java
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Arrays;
import java.util.List;

@RestController
public class DataController {

    @GetMapping("/api/data")
    public List<String> getData() {
        return Arrays.asList("Data1", "Data2", "Data3");
    }
}
```

## Sample Data
No specific sample data is required as the application will be fetching data from the Java backend.

## Evaluation Criteria
- Correctness: The application should function as intended.
- Code Quality: Clean, maintainable code with good practices.
- Testing: Adequate coverage with meaningful tests for both Angular and Java components.
- Error Handling: Proper handling of errors in the frontend.

## Submission Instructions
Please submit your completed code as a zip file containing all the relevant files. Ensure that your code is well-organized and includes instructions on how to run the application.