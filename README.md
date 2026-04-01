## FullStackOpen TypeScript course 2026
Exercises for the Part 9 of the FullStackOpen course


## Table of Contents
- [BMI Calculator](#bmi-calculator)
- [Exercise Calculator](#exercise-calculator)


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