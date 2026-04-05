Given an array of integers arr[] and an integer target. We need to build an expression out of arr[] by adding one of the symbols '+' or  '-' before each integer in arr[] and then concatenate all the integers. 
For example : if arr[] = [2, 1], you can add a '+' before 2 and a '-' before 1 and concatenate them to build the expression "+2-1".
Return the number of different expressions that can be built, which evaluates to target.

Note : An expression is considered different from another if the placement of '+' and '-' operators differs, even if the resulting value is the same. 

Examples :
```
Input: arr[] = [1, 1, 1, 1, 1], target = 3
Output: 5
Explanation: There are 5 ways to assign symbols to make the sum of nums be target 3.
-1 + 1 + 1 + 1 + 1 = 3
+1 - 1 + 1 + 1 + 1 = 3
+1 + 1 - 1 + 1 + 1 = 3
+1 + 1 + 1 - 1 + 1 = 3
+1 + 1 + 1 + 1 - 1 = 3
```
```
Input: arr[] = [1, 2, 3], target = 2
Output: 1
Explanation: There are 1 way to assign symbols to make the sum of nums be target 2(+1 -2 +3).
```
Constraints:
1 ≤ arr.size() ≤ 50
1 ≤ arr[i] ≤ 20
0 ≤ sum(arr) ≤ 1000
-1000 ≤ target ≤ 1000

```cpp
class Solution {
  public:
    int solve(int i, vector<int>&arr, int t, map<pair<int, int>, int>&dp){
        if(i==0){
            if(abs(arr[i])==abs(t)) return 1;
            return 0;
        }
        if(dp.count({i, t})) return dp[{i, t}];
        return dp[{i, t}]=(solve(i-1, arr, t-arr[i], dp)+solve(i-1, arr, t+arr[i], dp));
    }
  
    int totalWays(vector<int>& arr, int target) {
        //  code here
        int n=arr.size();
        map<pair<int, int>, int>dp;
        return solve(arr.size()-1, arr, target, dp);
    }
};

```
