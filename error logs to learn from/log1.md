
```cpp
#include<bits/stdc++.h>
using namespace std;


class Matrice {
    public:
        double* matrice;
        int *rows, *columns;
        // Constructor
        Matrice(double* matrice, int& rows, int& columns){
            this->matrice = matrice;
            this->rows = &rows;
            this->columns = &columns;
        }

        // Show matrice
        void display(){
            for(int i=0;i<*rows;i++){
                for(int j=0;j<*columns;j++){
                    printf("%lf ", *(matrice+i*(*columns)+j));
                }
                printf("\n");
            }
        }

        // Addition of matrices
        Matrice operator+(const Matrice &matrice){
            if((*rows)*(*columns) != ((*matrice.rows) * (*matrice.columns))){
                throw invalid_argument("Rows and Columns don't match");
            }

            double result [*rows][*columns];

            for(int i=0;i<*rows;i++){
                for(int j=0;j<*columns;j++){
                    *(*(result+i)+j) = *(this->matrice+i*(*columns)+j) + *(matrice.matrice+i*(*columns)+j);
                }
            }
            Matrice resultMatrice = Matrice(&result[0][0], *matrice.rows, *matrice.columns);
            return resultMatrice;
        }
};



int main(){
    double intmatrice[][3] = {{1,2,3},{2,3,4},{1,10,9}};
    int rows = 3, columns = 3;
    Matrice matrice1 = Matrice(&intmatrice[0][0], rows, columns);
    matrice1.display();
    Matrice matrice2 = Matrice(&intmatrice[0][0], rows, columns);
    printf("The result of addition\n");
    Matrice result = matrice1 + matrice2;
    result.display(); // This shows an error because the result is pointing to memory that were deallocated. When I made the result 2D array in the Matrice operator+, it remained valid only for that local scope. As we know, local variables are stored in the stack frame for that function or operator call. So once the call is done, the memory for tha gets deallocated which causes the values inside the result 2D array to get lost. 
}

```


# What I learned
This shows an error because the result is pointing to memory that were deallocated. When I made the result 2D array in the Matrice operator+, it remained valid only for that local scope. As we know, local variables are stored in the stack frame for that function or operator call. So once the call is done, the memory for tha gets deallocated which causes the values inside the result 2D array to get lost. 