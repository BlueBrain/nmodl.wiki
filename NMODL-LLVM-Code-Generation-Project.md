This page summarises various resources to get started with the NEURON, CoreNEURON and NMODL ecosystem.

## Introduction Computational Neuroscience [Background]
Before diving into the computational aspects of neurons, we could look at the following introductory videos. _Go through as much as you like and skip as much as you want_!

#### High Level!
- [x] [The Nervous System, Part 1: Crash Course A&P](https://www.youtube.com/watch?v=qPix_X-9t7E&feature=emb_title)
- [x] [The Nervous System, Part 2 - Action! Potential!](https://www.youtube.com/watch?v=OZG8M_ldA1M)
- [x] [The Nervous System, Part 3 - Synapses!:](https://www.youtube.com/watch?v=VitFvNvRIIY)

#### Bit More Serious!
Some more detailed lectures from  [Neuronal Dynamics - Computational Neuroscience course](https://lcnwww.epfl.ch/gerstner/NeuronalDynamics-MOOCall.html). Don't need to get into all details but first 2-3 weeks give basic understanding:

#### A first simple neuron model 
- [x] Part 1 - [Neurons and Synapses : Overview (10 min)](http://www.youtube.com/watch?v=uE9_1b4gE3A)
- [x] Part 2 - [The Passive Membrane (21 min)](http://www.youtube.com/watch?v=l3hvrx33lZc)

#### The Hodgkin-Huxley model and detailed ion-current based neuron models
- [x] Part 1 - [Biophysics of neurons (5 min)](http://www.youtube.com/watch?v=IpKthrlfGjQ)
- [x] Part 2 - [Reversal potential and Nernst equation (11 min)](http://www.youtube.com/watch?v=H0LMf2caFRM)
- [x] Part 3 - [Hodgkin-Huxley Model (23 min)](http://www.youtube.com/watch?v=lCa-yAW5kyw)

This should give you sufficient vocabulary to get started!

## Introduction to NEURON Simulator [Background]

To get an idea of how NEURON simulator is used, here are some video tutorials. Don't need to have thorough understanding of everything but to just get high level picture of NEURON simulator:
- [x] [NEURON scripting introduction](https://www.youtube.com/watch?v=apmkSsIcGJ8&feature=youtu.be)
- [x] [Using Neuron + Python for parallel simulation](https://www.youtube.com/watch?v=D31P1JnnHuA) (first 30 mins)

Here is [another (old) NEURON tutorial](http://web.mit.edu/neuron_v7.4/nrntuthtml/index.html) by Andrew Gillies and David Sterratt. This is quite old with the HOC scripting interface but introduces some of the concepts step-by-step. It's sufficient to skim through the first two parts. If case you want to try example snippets (**not necessary to do so**), make sure to install NEURON via pip as:

```
pip3 install neuron #on linux and os x
```

- [x] [Part A](http://web.mit.edu/neuron_v7.4/nrntuthtml/tutorial/tutA.html)
- [x] [Part B](http://web.mit.edu/neuron_v7.4/nrntuthtml/tutorial/tutB.html)

#### Documentation
- [Neuron documentation page](https://www.neuron.yale.edu/neuron/static/py_doc/index.html)
- [Neuron documentation related to NMODL](https://www.neuron.yale.edu/neuron/static/py_doc/modelspec/programmatic/mechanisms/nmodl.html)

## Building LLVM based compiler from scratch : Flex, Bison, AST and LLVM IR

Below from Loren Segal is simplest and complete tutorial I have seen that put together flex, bison, AST and LLVM code generation. It's based on ancient LLVM version but gives fairly good idea of what it requires to integrate LLVM. I "think" we will use similar approach in NMODL toolchain.
- [x] [Writing Your Own Toy Compiler Using Flex, Bison and LLVM](https://gnuu.org/2009/09/18/writing-your-own-toy-compiler/)

## Language Frontend with LLVM Tutorial 

Classic tutorial for any LLVM related work:

- [x] [My First Language Frontend with LLVM Tutorial](https://llvm.org/docs/tutorial/MyFirstLanguageFrontend/index.html)

## Introduction to NMODL (TODO/WIP)

This is where we start with the main relevant part of the project. We will update this section with better resources. To get some background, we can start with:

- [x] [Part D](http://web.mit.edu/neuron_v7.4/nrntuthtml/tutorial/tutD.html) (corresponding [presentation](http://www.cs.otago.ac.nz/cosc422/Lectures/422_L11_tutD2_CaT.pdf)). Just read through it for now.
- [x] [Neuron & NMODL paper](https://www.neuron.yale.edu/neuron/static/papers/nc2000/nmodl400.pdf) (useful only for obtaining more detailed information on NMODL constructs if needed)

## References for LLVM code generation

* Mapping High Level Constructs to LLVM IR : Sufficient Details [Page](https://mapping-high-level-constructs-to-llvm-ir.readthedocs.io/en/latest/README.html) 
* Compiling to LLVM IR : Good Summary [Page](https://www.usna.edu/Users/cs/wcbrown/courses/F19SI413/lab/l13/lab.html)
* Explicit vectorisation pass at LLVM IR [page](https://www.cs.cornell.edu/courses/cs6120/2019fa/blog/llvm-autovec/)
* Intro to LLVM IR : https://m.youtube.com/watch?v=m8G_S5LwlTo

## GitHub Projects

Here are some GitHub projects that could be useful (to search some implementation aspects) 
- Taichi programming language : https://github.com/taichi-dev/taichi/blob/master/taichi/codegen/codegen_llvm.cpp
- Halide programming language : https://github.com/halide/Halide/blob/master/src/CodeGen_LLVM.cpp
- Clay : programming language designed for Generic Programming : https://github.com/jckarter/clay/blob/db0bd2702ab0b6e48965cd85f8859bbd5f60e48e/compiler/codegen_op.cpp
- Wrapper over LLVM for generating : https://github.com/pdziepak/codegen
- COAT: COdegen Abstract Types : https://github.com/tetzank/coat/tree/master/include/coat/llvmjit
- symengine : https://github.com/symengine/symengine/blob/9fc2716cab4a6d2d89a3f9d765a04ef1594c6bcf/symengine/llvm_double.cpp


## Generating Efficient Code

* https://llvm.org/docs/Frontend/PerformanceTips.html
* https://software.intel.com/content/www/us/en/develop/articles/optimizing-llvm-code-generation-for-data-analytics.html


## Vectorisation related papers

* Loop Optimisation Framework : https://arxiv.org/pdf/1811.00632.pdf
* Halide DSL and vectorisation approach, see section 4.5: http://people.csail.mit.edu/jrk/halide-pldi13.pdf 

## How To

* How Clang Compiles a Function : https://blog.regehr.org/archives/1605 
* How LLVM Optimizes a Function : https://blog.regehr.org/archives/1603 
* How LLVM vectoriser work : https://llvm.org/devmtg/2012-04-12/Slides/Hal_Finkel.pdf

## SIMD scatter add

* https://stackoverflow.com/questions/49293203/simd-instruction-for-updating-value-at-address-present-in-array
* https://stackoverflow.com/questions/46012574/per-element-atomicity-of-vector-load-store-and-gather-scatter
* https://llvm.org/devmtg/2013-11/slides/Demikhovsky-Poster.pdf

## NMODL to LLVM IR 

NMODL kernels are of the form:

```
VOID nrn_state_hh(){
    INTEGER id
    for(id = 0; id<node_count; id = id+1) {
        INTEGER node_id, ena_id, ek_id
        DOUBLE v
        node_id = node_index[id]
        ena_id = ion_ena_index[id]
        ek_id = ion_ek_index[id]
        v = voltage[node_id]
        ena[id] = ion_ena[ena_id]
        ek[id] = ion_ek[ek_id]
        m[id] = m[id]+(1.0-exp(dt*((((-1.0)))/mtau[id])))*(-(((minf[id]))/mtau[id])/((((-1.0)))/mtau[id])-m[id])
        h[id] = h[id]+(1.0-exp(dt*((((-1.0)))/htau[id])))*(-(((hinf[id]))/htau[id])/((((-1.0)))/htau[id])-h[id])
        n[id] = n[id]+(1.0-exp(dt*((((-1.0)))/ntau[id])))*(-(((ninf[id]))/ntau[id])/((((-1.0)))/ntau[id])-n[id])
    }
}
```

Questions:

* How this should be transformed to LLVM IR? esp. vector form?
* Instead of creating serial code then vectorising, we can use vector types directly?
