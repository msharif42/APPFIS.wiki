APPFIS is a header-only library that simplifies the build process. You don't need to build the library, and you don't need to specify the compiled library during the link step of the build. You only need to add the **Appfis.hpp** file in your application to use the library. 


# Initialization & Finalization

The simplest way to initialize APPFIS is by calling the following function:

`APPFIS::Initialize(int argc, char* argv[], int dataDim, int partitionDim, Attribute attribute = ATTRIBUTE);`

Where **dataDim** represents the dimension of your data and **partitionDim** represents the process partition topology you want to use. Currently, APPFIS supports 3 dimensions (1D, 2D, 3D) and values are defined as:

* APPFIS::DIM_1D
* APPFIS::DIM_2D
* APPFIS::DIM_3D

The **Initialize** function can take one additional parameter which is the following struct:

```
struct Attribute {
    Attribute() : ghostLayer(1), threads(1), periodic(false), overlap(false) {}
    int ghostLayer;
    int threads;
    bool periodic;
    bool overlap;
} ATTRIBUTE;
```

* **ghostLayer**: Number of additional layers needed to compute stencil
* **threads**: Number of openMP threads per process
* **periodic**: Computation pattern is periodic/warp around or not
* **overlap**: Computation-communication optimization is used or not

At the end of each program, APPFIS needs to be shut down in order to free resources; do this by calling APPFIS::Finalize().

**Example Code:**
```
#include "Appfis.hpp"

int main(int argc, char* argv[]) {
    APPFIS::Initialize(argc, argv, APPFIS::DIM_2D, APPFIS::DIM_2D);

    APPFIS::Finalize();
}
```

```
#include "Appfis.hpp"

int main(int argc, char* argv[]) {
    APPFIS::Attribute attribute;
    attribute.threads = 2;
    attribute.overlap = true;
    attribute.ghostLayer = 1;
    attribute.periodic = true;

    APPFIS::Initialize(argc, argv, APPFIS::DIM_3D, APPFIS::DIM_3D, attribute);

    APPFIS::Finalize();
}
```


# Grid

An APPFIS **Grid **object is the object that contains data of the domain and communication buffer along with other helper objects that helps to compute. The general constructor of Grid class:

```
Grid<T>(int nDim, int* dims, GRID_TYPE gridType);
Grid<T>(int nDim, int dimX, int dimY, int dimZ, GRID_TYPE gridType);
```

* Template parameter (**T**) to specify the type of entries (int, double, and float)
* The number of dimensions represents by **nDim**
* The values of each dimension can be set using an array **dims** or passing separate values
* APPFIS supports 2 types of grid (**GRID_TYPE**):
    * **APPFIS::DUAL** - If your data has both the current and next state
    * **APPFIS::SINGLE** - If only one state is needed
* APPFIS handles array allocation and deallocation automatically


**Example Code:**
```
APPFIS::Grid<int> grid1(APPFIS::DIM_2D, 1024, 1024, APPFIS::DUAL);
APPFIS::Grid<double> grid2(APPFIS::DIM_2D, 1024, 1024, APPFIS::SINGLE);
```

By default, only memory is allocated for sub partition data (data of a process). If needed any rank can allocate whole data in memory and put initial values. **APPFIS::Scatter** method can send data into each partition.

```
if (APPFIS::IsMaster()){
    grid1.AllocateFullGrid();
    //put initial values
}
APPFIS::Scatter(grid1.GetFullGrid(), grid1.GetSubGrid());
```

**GetFullGrid()** and **GetSubGrid()** can be used to get the **APPFIS::Array** object which contains the data array. **GetSubGrid()** returns a pointer of **APPFIS::Array** object that contains the portion of data of that process and **GetSubGridNext()** returns the pointer of next state data in case of **DUAL** grid type. You can use **APPFIS::Gather** to collect data from each partition to master rank.

```
APPFIS::Gather(grid1.GetFullGrid(), grid1.GetSubGrid());
```


# Array

An APPFIS **Array** object contains raw data in a one-dimensional array although the input data can be multi-dimensional. The general constructor of **Array** class:

```
Array<T>(int nDim, int* dims);
Array<T>(int nDim, int dimX, int dimY, int dimZ);
```

* Template parameter (**T**) to specify the type of entries (int, double, and float)
* The number of dimensions represents by **nDim**
* The values of each dimension can be set using an array **dims** or passing separate values
* To get and set a value in a specific position one can use the Get and Set method respectively

**Example Code:**
```
APPFIS::Array<int> arr1(APPFIS::DIM_2D, 1024, 1024);
APPFIS::Array<double> arr2(APPFIS::DIM_2D, 1024, 1024);

//i and j are index in x and y direction
arr1.Set(i, j, 1);
double val = arr2.Get(i, j);
```

You can easily read from binary and ASCII files to load data in **Array** object. You can also write the values of **Array** object in a binary or ASCII file.

```
void LoadAsciiFile(const std::string& filePath, int headerSize = 0);
void SaveBinaryFile(const std::string& filePath);
```


# Config

An APPFIS **Config** object holds all the custom configurations for the execution of a stencil function or simply means how you want to execute the stencil function. Example constructors:

```
Config<T>(Grid<T>& g);
Config<T>(Grid<T>& g, int skipStartX, int skipEndX, int skipStartY, int skipEndY, int skipStartZ, int skipEndZ);
Config<T>(int dimX, int skipStartX, int skipEndX, int dimY, int skipStartY, int skipEndY, int dimZ, int skipStartZ, int skipEndZ);
```

* The most simple way is to pass a **Grid** object to create a **Config** object if you need to compute all the data points of that **Grid** object
* If needed you can skip some points from the beginning and end to exclude them from the computation

```
APPFIS::Config<int> config(grid);
APPFIS::Config<int> config2(grid, 5, 3, 2, 4);
```

To have a better understanding of the equivalent meaning of the above two lines is described below.

```
for(int i=0; i<dimX; i++){
    for(int j=0; j<dimY; j++){
    }
}

for(int i=5; i<dimX-3; i++){
    for(int j=2; j<dimY-4; j++){
    }
}
```

One important use of **Config** object is to declare **Grid** objects which need to update and data exchange between processes after the computation. You can add them the using **GridsToUpdate()** function in **Config** class.

```
config.GridsToUpdate(grid);
config2.GridsToUpdate(grid2, grid3);
```


# Initialize & Finalize Execution

Once you are done with all the other initialization (data input, scatter, config, etc) and you are about to call the computation function, you need to call the **APPFIS::InitializeExecution** before that. It takes **Grid** object as a parameter. You need to pass all the **Grid** object that you want to use for computation. Different datatype **Grid** object needs to pass separately.

```
APPFIS::Grid<int> grid1(APPFIS::DIM_2D, 1024, 1024, APPFIS::DUAL);
APPFIS::Grid<int> grid2(APPFIS::DIM_2D, 1024, 1024, APPFIS::SINGLE);
APPFIS::Grid<double> grid3(APPFIS::DIM_2D, 1024, 1024, APPFIS::SINGLE);

APPFIS::InitializeExecution(grid1, grid2);
APPFIS::InitializeExecution(grid3);
```

**InitializeExecution** make sure to allocate memory and initialization needed for different architectures based on compile configuration. Similar to **InitializeExecution**, **APPFIS::FinalizeExecution** make sure the necessary steps are needed for further use of grids (Gather, output, etc.). But, you don't need to finalize all grids just those which you want to use further.

```
APPFIS::FinalizeExecution(grid1);
```


# Stencil

To declare and use a function to calculate the stencil equations you need to declare them inside **APPFIS** namespace as a function prototype. You can only change the **User-defined parameters**, other things should remain just like below.

```
namespace APPFIS
{
    PARALLEL void STENCIL(const int i, User-defined parameters...); //1D
    PARALLEL void STENCIL(const int i, const int j, User-defined parameters...); //2D
    PARALLEL void STENCIL(const int i, const int j, const int k, User-defined parameters...); //3D
}
```

For example, In a game of life simulation, we can declare the function like:

```
namespace APPFIS
{
    PARALLEL void STENCIL(const int i, const int j, APPFIS::Array<int>* curGeneration, APPFIS::Array<int>* nextGeneration);
}

PARALLEL void STENCIL(const int i, const int j, APPFIS::Array<int>* curGeneration, APPFIS::Array<int>* nextGeneration){
    //calculation
}
```

If you need multiple functions with the same number of parameters, one possible solution is to add additional dummy parameters to use the function overloading capability.


```
namespace APPFIS
{
    PARALLEL void STENCIL(const int i, const int j, APPFIS::Array<int>* curGeneration, APPFIS::Array<int>* nextGeneration);
    PARALLEL void STENCIL(const int i, const int j, APPFIS::Array<int>* curGeneration, APPFIS::Array<int>* nextGeneration, int dummy);
    PARALLEL void STENCIL(const int i, const int j, APPFIS::Array<int>* curGeneration, APPFIS::Array<int>* nextGeneration, double dummy);
}
```


# Execution

To execute a stencil function you can use **APPFIS::Execute**. The first parameter it takes is a **Config** object to define the custom execution policy. The rest of the parameters should maintain the order as the calling **STENCIL** function. For example, the execution of game of life stencil,

```
APPFIS::Execute2D(config, grid.GetSubGrid(), g.GetSubGridNext());
```

Remember, you don't need to pass any argument for index (i, j, k), **APPFIS** will handle that.

Another example of declaring and calling a stencil function.

```
namespace APPFIS
{
    PARALLEL void STENCIL(const int i, const int j, const int k, APPFIS::Array<int>* curArr, APPFIS::Array<int>* nextArr, int coff);
}

PARALLEL void STENCIL(const int i, const int j, const int k, APPFIS::Array<int>* curArr, APPFIS::Array<int>* nextArr, int coff){
    //calculation
}

APPFIS::Execute3D(config, grid.GetSubGrid(), g.GetSubGridNext(), 10);
```


# Reduction

**APPFIS** has build-in reduction support for multiple operators (sum, max, min). You need to pass the reduction variable after the **Config** object and need to use **APPFIS::ExecuteReduce**.

```
int sum = 0;
APPFIS::Execute2DReduce(config, sum, APPFIS::SUM, grid);
```