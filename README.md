print("---BMI Calculator---")
weight = float(input("Enter your weight: "))
height = float(input("Enter your height: "))
bmi = weight / (height / 100) ** 2
if bmi < 18.5:
    print("You are Underweight BMI is %.2f"% bmi)
elif bmi >= 18.5 and bmi <= 22.9:
    print("You are Normal BMI is %.2f"% bmi)
elif bmi >= 23.0 and bmi <= 24.9:
    print("You are Overweight BMI is %.2f"% bmi)
elif bmi >= 25.0 and bmi <= 29.9:
    print("You are Obesity BMI is %.2f"% bmi)
else:
    print("You are Morbid Obesity BMI is %.2f"% bmi)
