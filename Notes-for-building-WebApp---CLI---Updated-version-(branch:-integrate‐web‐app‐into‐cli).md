* After download

> ...% cd CyberDefense
>

* Recommended: setup and initialize a separate python venv

For example: 

> ...% cd ..
>
> ...% python3.14 -m venv VENV
>
> ...% source VENV/bin/activate

(This leaves the venv python environment at the same directory level as CyberDefense itself, this is not required but works well)

* Load Python required libraries:

>...% cd CyberDefense
>
>...% pip -r requirements.txt

* Build feature extraction tool

We now use a C++ tool that is included in the source (mrtprocessor) that uses CMake to build.  You need to have a C++20 standard compiler available and the CMakeBuild tool

>...% cd src/mrtprocessor
>
>...% cmake -B cmake-build-debug .
>
>...% cd cmake-build-debug
>
>...% make -j 4 

* Runtime Environment for Flask:

>...% cd ../..
>
>...% export FLASK_APP=app.py
>
>...% export FLASK_ENV=development
>
>...% export PYTHONPATH=./src

* Run Flask:

>...% flask run

* Run command line version:

> ...% export PYTHONPATH=src
>
> ...% python cyberdefense.py -h

A typical complete run would look like:

> ...% python cyberdefense.py download -b 20050524 -e 20050526
>
> ...% python cyberdefense.py extract -b 20050524 -e 20050526
>
> ...% python cyberdefense.py labelgen --ab 20050525T0400 --ae 20050525T1200
>
> ...% python cyberdefense.py partition -c 60 --rrnseq 20
>
> ...% python cyberdefense.py train -c 60
>
> ...% python cyberdefense.py run -c 60


