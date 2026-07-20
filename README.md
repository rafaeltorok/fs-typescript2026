## FullStackOpen TypeScript course 2026
Exercises for the Part 9 of the FullStackOpen course


## Table of Contents
- [Express Server](#express-server)
  - [Running the tests](#running-the-tests)
- [BMI Calculator](#bmi-calculator)
- [Exercise Calculator](#exercise-calculator)


## Express Server
Backend server to be used with both the [BMI Calculator](#bmi-calculator) and [Exercise Calculator](#exercise-calculator) apps.

### Setup
Install dependencies
```bash
cd ./expressServer && npm install && npm start
```

### Usage
#### BMI Calculator app
Make a GET request to http://localhost:3003/bmi with both **height** and **weight** values (Example):
```bash
curl -G 'localhost:3003/bmi' \
  -d height=180 \
  -d weight=72
```

- Response (Example):
  ```bash
  {"result":"Normal range"}
  ```

Or with HTTPie
```bash
http GET 'localhost:3003/bmi?height=180&weight=72'
```

#### Exercises Calculator app
Make a POST request to http://localhost:3003/exercises with both the **daily_exercises** and **target** hours on the request body (Example)
```json
{
  "daily_exercises": [1, 0, 2, 0, 3, 0, 2.5],
  "target": 2.5
}
```

Should return an output (Example)
```json
{
  "periodLength": 7,
  "trainingDays": 4,
  "success": false,
  "rating": 1,
  "ratingDescription": "bad",
  "target": 2.5,
  "average": 1.2142857142857142
}
```

### Running the tests
Run all tests for both the `/bmi` and `/exercises` routes
```bash
npm run test
```

Run only a single test script
```bash
npm run test -- ./__tests__/bmi.test.ts
npm run test -- ./__tests__/exercises.test.ts
```


## BMI Calculator
The results were based on the [NHS UK⇗](https://www.nhs.uk/health-assessment-tools/calculate-your-body-mass-index/calculate-bmi-for-adults) rating system.

### Setup
Install dependencies
```bash
cd ./bmiCalculator && npm install
```

### Usage
Enter the Height (in cm) followed by the Weight (in kg)
```bash
npm run calculateBmi 180 91
```


## Exercise Calculator
### Setup
Install dependencies
```bash
cd ./exerciseCalculator && npm install
```

### Usage
Enter the target followed by the number of total hours for each day
```bash
# Target: 2, Hours: [1, 0, 2, 4.5, 0, 3, 1, 0, 4]
npm run calculateExercises 2 1 0 2 4.5 0 3 1 0 4
```