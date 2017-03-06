Build notes (things to remember as I struggle to install dependencies and build)

 * Won't work with g++ 4.8.4 (doesn't support c++14, which we use for make_unique. Could work around?)
 * For cityhash and numactl:
  1. clone/download the repo
  2. run ```./configure --prefix=($path_to_multiversioning)/libs```  This should point the makefile to the directory we want the libraries to go into
  3. run ```make install``` to build the libraries and stick them in ```/libs```
 * For gtest, instructions should be similar, but I haven't gotten it to work. Attempt:
  1. clone repo
  2. ```mkdir ../gtestoutput; cd ../gtestoutput```
  3. ```cmake -DCMAKE_INSTALL_PREFIX:PATH=($path_to_multiversioning)/libs ../googletest```
  4. ```make```
  5. ```make install```
Up to here, I think everything is correct.

