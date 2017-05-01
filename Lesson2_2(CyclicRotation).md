#Task(CyclicRotation)

    A zero-indexed array A consisting of N integers is given. Rotation of the array means that each element is shifted right by one index, and the last element of the array is also moved to the first place.

    For example, the rotation of array A = [3, 8, 9, 7, 6] is [6, 3, 8, 9, 7]. The goal is to rotate array A K times; that is, each element of A will be shifted to the right by K indexes.

    Write a function:

    vector<int> solution(vector<int> &A, int K);

    that, given a zero-indexed array A consisting of N integers and an integer K, returns the array A rotated K times.

    For example, given array A = [3, 8, 9, 7, 6] and K = 3, the function should return [9, 7, 6, 3, 8].

    Assume that:

    N and K are integers within the range [0..100];
    each element of array A is an integer within the range [−1,000..1,000].
    In your solution, focus on correctness. The performance of your solution will not be the focus of the assessment.

    Copyright 2009–2017 by Codility Limited. All Rights Reserved. Unauthorized copying, publication or disclosure prohibited.

#Solution 

    vector<int> solution(vector<int> &A, int K) {
        // write your code in C++14 (g++ 6.2.0)
        unsigned int l = A.size();
        if(l < 2 || (l + K) % l == 0) {
            return A;
        }
        unsigned int t = l - 1;
        unsigned int i = (t + K) % l;
        for(unsigned int j = 0; j < l - 1; ++j) {
            // cout << " i = " << i << " t = " << t << endl;
            if( t == i ) {
                t--;
                i = (t + K) % l;
            }else{
                swap(A[t], A[i]);
                i = (i + K) % l;
            }
        }
        
        return A;
    }