# C-project_Group8
# Sustainable Agriculture & Crop Water Planner 

## About the Project

Sustainable Agriculture & Crop Water Planner is a simple C programming project developed to help estimate the daily water requirement of different crops.

The main idea behind this project is to make water planning easier. The user can enter the available daily water budget and the cultivation area of different crops. The program then calculates the estimated water requirement and tells the user whether the available water is sufficient or not.

## Problem Addressed

Water is an important resource in agriculture, and using it without proper planning can lead to unnecessary wastage.

This project provides a simple way to estimate how much water is required for a planned cultivation area before irrigation. It compares the estimated requirement with the available water budget so that the user can understand whether the planned usage is within the available limit.

## Crops Included

The current version of the program works with five crops:

- Wheat
- Rice
- Maize
- Mustard
- Tomato

Each crop has a predefined water requirement stored in the program.

## How the Program Works

The program is menu-driven and provides five options:

1. View the predefined water requirements of the crops.
2. Enter the available daily water budget.
3. Enter the cultivation area for all five crops.
4. Generate the crop water demand report.
5. Exit the program.

For each crop, the program calculates the estimated water demand using:

**Water Demand = Cultivation Area × Water Rate**

After calculating the requirement of all crops, the program adds them together and compares the total with the available daily water budget.

Depending on the result, the program shows whether the water situation is **SAFE, OPTIMAL, WARNING, or No Data**.

## Sample Result

In our tested program run:

- **Available Water Budget:** 5000 litres/day
- **Total Water Requirement:** 2345 litres/day
- **Water Remaining:** 2655 litres/day
- **Status:** SAFE

This means that the available water is sufficient for the cultivation areas entered in this example.

## C Programming Concepts Used

The project uses basic C programming concepts such as:

- Arrays
- Functions
- Loops
- Switch-case
- Arithmetic operations
- Strings
- Input validation
- Pointers

## Input Validation

The program also performs basic validation. If a negative value is entered for the water budget or cultivation area, the program resets that value to zero. This prevents negative values from affecting the water-demand calculation.

## Sustainability and SDG Connection

The project is connected with:

**SDG 2 – Zero Hunger:**  
It supports the idea of sustainable food production by encouraging planned use of irrigation water for crop cultivation.

**SDG 12 – Responsible Consumption and Production:**  
It promotes responsible use of water by comparing crop demand with the amount of water available before it is used.

## Limitations

This is an educational C programming project. The crop water rates used in the program are predefined values and should not be considered actual agricultural recommendations.

The current version:

- Supports only five predefined crops.
- Does not save data after the program is closed.
- Uses basic input handling.
- Does not consider factors such as soil type, climate, season or rainfall.

## Future Improvements

The project can be improved in the future by:

- Adding more crops.
- Allowing users to enter their own water rates.
- Saving previous plans using file handling.
- Adding better input validation.
- Considering soil, climate and seasonal conditions.

## Team Members – Group 8

- **Vansh Brajpuriya** – SAP ID: 590031850
- **Shaurya Ramola** – SAP ID: 590033199
- **Nakul Sharma** – SAP ID: 590031972
- **Vaibhav Sandhu** – SAP ID: 590032741
- **Yash Gautam** – SAP ID: 590030165

## Conclusion

This project shows how basic C programming concepts can be used to solve a simple real-life resource-planning problem. The Crop Water Planner calculates estimated crop water demand and compares it with the available water budget, helping the user understand whether the planned water usage is within the available limit.
