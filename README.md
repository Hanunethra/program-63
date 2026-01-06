# program-63
X = [[8, 5, 1],
     [9, 3, 2],
     [4, 6, 3]]

Y = [[8, 5, 3],
     [9, 5, 7],
     [9, 4, 1]]

result = [[0, 0, 0],
          [0, 0, 0],
          [0, 0, 0]]

for i in range(len(X)):
    for j in range(len(X[0])):
        result[i][j] = X[i][j] + Y[i][j]

for k in result:
    print(k)

Output:

[16, 10, 4]
[18, 8, 9]
[13, 10, 4]

Pgm 81;
X = [[8, 5, 1],
     [9, 3, 2],
     [4, 6, 3]]

Y = [[8, 5, 3],
     [9, 5, 7],
     [9, 4, 1]]

result = [[0, 0, 0],
          [0, 0, 0],
          [0, 0, 0]]

for i in range(len(X)):
    for j in range(len(Y[0])):
        for k in range(len(Y)):
            result[i][j] += X[i][k] * Y[k][j]

for x in result:
    print(x)

Output;

[118, 69, 60]
[117, 68, 50]
[113, 62, 57]

