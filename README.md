// Calorie-Calculator Code

#include <iostream>
#include <iomanip>
#include using namespace std;

int main() {

// Declaring Constants
const int BIG_MAC_CALORIES = 563;
const int FRIES_CALORIES = 378;
const int SHAKE_CALORIES = 530;
const int JOGGING_BURN = 398;
const int RUNNING_BURN = 557;

// Declaring Variables
int big_mac_count;
int fries_count;
int shake_count;

int big_mac_total;
int fries_total;
int shake_total;
int total_calories;

double jog_hours;
double run_hours;

// User Input
cout << "How many Big Macs? ";
  cin >> big_mac_count;

cout << "How many Medium Fries? ";
  cin >> fries_count;

cout << "How many Small Shakes? ";
  cin >> shake_count;

// Calculations
big_mac_total = big_mac_count * BIG_MAC_CALORIES;
fries_total = fries_count * FRIES_CALORIES;
shake_total = shake_count * SHAKE_CALORIES;

total_calories = big_mac_total + fries_total + shake_total;

jog_hours = (double)total_calories / JOGGING_BURN;
run_hours = (double)total_calories / RUNNING_BURN;

// Displaying Output
cout << fixed << setprecision(2);
cout << "Calories from Big Macs: " << big_mac_total << endl;
cout << "Calories from Fries: " << fries_total << endl;
cout << "Calories from Shakes: " << shake_total << endl;

cout << "Total Calories: " << total_calories << endl;

cout << "Hours to Jog: " << jog_hours << " hours" << endl;
cout << "Hours to Run: " << run_hours << " hours" << endl;

return 0;
}
