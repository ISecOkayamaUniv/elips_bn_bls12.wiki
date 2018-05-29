# ELiPS: Coding Guideline

[Some formating is changed while exporting from Dropbox paper. Here is the original document [Dropbox Link](https://paper.dropbox.com/doc/ELiPS-Coding-Guideline--ADsY~jMmNZ5eh3nRkJLT2d0_AQ-Z0nHnnHbSJPeNY1EE6fvY)]
> For a piece of code, it is more important to be correct than to be fast.
> It is more important to be maintainable than to be fast.
> Fast code that is difficult to maintain will not usable in future.

**ELiPS**: Stands for ***Efficient Library for Pairing based Security.***
This document will describe the coding guideline to make codes consistent and easy to maintain and expandable in the future. Another important target for this document is to give explicit commenting styles in the code to make easier creating documentation by [**doxygen**](http://www.stack.nl/~dimitri/doxygen/) tool. 

----------
# Naming conventions

This section describes the naming convention of source files and functions and data structures. There are several coding guide lines for C language based project already exist. Each of them are targeted based on general or specific needs. Therefore, we will make one, for our own convenience and easy understanding between the coders and readers/users of the library. This naming guideline *is not final and fixed* but for now we will follow this. It can be modified and changed and adapted in future if our need or requirement demands. But the most important thing is the change of style should be well documented for reference to ensure that  when any new member start coding in this library he can find himself well guided and also maintainability holds.


## Naming source files

We will use **prefix** “ELiPS” for naming before every header file (.h) and source file (.c). For example if we make a header files for `***prime field arithmetic***`, then the standard name will be `ELiPS_Fp.h` ****and `ELiPS_Fp.c` ****
**Important** thing to remember that the name of the file should be self descriptive. `SELF DESCRIPTIVE` means, from the name of the file the reader can easily understand the to general functionality of the source.

**Following Important properties are expected to keep in mind while writing code**

- Create separate `Header_File.h` and `Source.c` , where these files will only implement some modules of functionality that is not shared with other functionality. 
- For example if you implement functionalities related to `prime field` then create a `ELiPS_Fp.h` and `ELiPLS_Fp.c`. This two files will only contain functions and data structures related to `Fp` arithmetic and their implementation. No functionalities that is related to `Fp2` will be in this two files. For `Fp2` make separate source files.
- Always use `ifndef` header guard to avoid `cyclic header` problem as follows
    #ifndef config_h
    #define config_h
    ...code
    #endif


- Used unique name for header guard. The best practice would same name of the file with postfix `_h` . See the example above for `config.h` header file.
-  Java and C# uses camel case for naming source files. But we will use underscore “_” between two separate meaning terms. For example, let us consider creating source files that will implement  `Optimal Miller's Algorithm for KSS16 curve`. We can name the header file as follows `**ELiPS_KSS16_Opt_Miller.h**`. Here, general reader who are familiar with pairing can easily understand `**Opt**` is for `Optimal`. Another important point is, we **do not** write `**OPT**`, since only the first letter of the significant word is written in upper case letter. Similar thing happens for `**Miller**`. But for `**KSS16**` ****each upper case letter means significant words.
## Function naming
- Keep functions name all lower case letter **except** the mathematical terms, which are usually written in upper case  letter.  For example, while writing journal/conference paper, we represent finite fields as $$\mathbb{F}_{p} \mathbb{F}_{p^2}$$, which can be written as `Fp`, and `Fp2` in function name.
- Choose minimal word to express the true purpose of the function. For example,  `**Fp2_add**` is the function name, where we can choose `Fp_``**addition/summation/sum**`. But `**add**` gives the complete meaning for adding two integers with minimal word.
    extern void Fp2_add(struct Fp2 *ANS,struct Fp2 *A,struct Fp2 *B);
- Distinct words are separated by underscore `_`.  For example `Fp2`, `frobenius`, `map` are 3 distinct words separated as follows.
    extern void Fp2_frobenius_map(struct Fp2 *ANS, struct Fp2 *A);
- The order of words should be arranged in such a way that gives the best understanding of the purpose of the function i.e. in the above example  `frobenius_Fp2_map` or `frobenius_map_Fp2`  is not as meaningful as `Fp2_frobenius_map`. 
- Follow the exiting code for the naming references.
## Data structure naming
| Macro           | - All upper case letter while declaring constants. `#define ORDER_R`
- Do not add preceding underscore since they are reserved for OS.
- While using MACRO for functions use Function naming styles.                                                                                                                                                                                                                                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Variable        | - Use lower case letter for primitive types. `extern mpz_t prime`, `extern int is_set_params`
- Only use upper case letter when writing math term like $$\mathbb{F}_{p}$$ as Fp

**Global scope variable**

- Always use `extern` keyword before declaring variable in global scope

**Local scope variable**

- Always use `static` keyword when using variable in file scope.
- Local variable to function scope is also expected to meaning full name except. For example, its better to name `int ans` that `int a`. |
| Exception       | Variable that represents rational points can be named upper case letter, i.e.  `P` `Q`, `G1`, `G2`                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Struct and Enum | Names are given similar to variable name.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

# Coding habits for consistency

In order to keep the code consistent, please use the following conventions. From here on `G**ood**’ and `**Bad**’ are used to attribute things that would make the coding style **match**, or not match. 

## Indentation 

Use `tabs with = 4 spaces`   and  `indent width = 4 spaces` (and configure your IDE to show a size of 4 spaces for them) for writing your code . If you are modifying someone else’s code, try to keep the coding style similar.

## Putting Spaces

Use a space before an opening parenthesis when calling functions, or indexing, like this:

    method (a);
    b [10];

**Table of Good and Bad coding habits in context of matching existing code.**

| **Good**                                            | **Bad**                                                                     |
| --------------------------------------------------- | --------------------------------------------------------------------------- |
| `method (a);`
`array [10];`                         | `method ( a );`
`array[ 10 ];`                                              |
| `A->PoI = TRUE;`                                    | `A->PoI=TRUE;`                                                              |
| `Fp_set (&A->x, &B->x);` space between the argument | `Fp_set (&A->x,&B->x);`
`Fp_set( &A->x,&B->x );`
`Fp_set ( &A->x, &B->x );` |
| `for (i = 0; i < 10; i++)`                          | `for(i=0;i<10;i++)`                                                         |
| `if (a == 1)`                                       | `if (a==1)`
`if(a==1)`
`if( a==1 )`                                         |

## Curly Braces 

**Control statement (if, for, while)**

Good

    if (a) {
        code ();
    }

Bad

    if (a)
        code ();

Good

    if (a) {
        method_add (a);
        method_mul (a);
    }

Bad

    if (a) 
    {
        code ();
        code ();
    }

Good

    if (a) {
        if (b) {
            code ();
        }
    }

Bad

    if (a) {
        if (b) 
            code ();
    }

Bad

    if (a)
        if (b)
            code ();

Good 

    if (dingus) {
            ...
    } 
    else {
            ...
    }

Bad

    if (dingus) {
            ...
    } else {
            ...
    }

Good

    for (i = 0; i < 10; i++) {
        if (something (i)) {
            do_more ();
        }
    }

Bad

    for (i = 0; i < 10; i++)
    {
        if (something (i))
        {
            do_more ();
        }
    }

**Functions**
Good

    void method (){
      ...
    }

Bad

    void method ()
    {
      ...
    }

**Multiline Parameters**
Good

    void method_name (result pointer,
                           input 1,
                           input 2,
                           input 3,
                           inpput 4) {
    }


    void method_name (result pointer, input 1,
                     input 2, input 3, inpput 4) {
    }

Bad

    void method_name (result pointer
                      , input 1 
                      , input 2
                      , input 3
                      , inpput 4) {
    }


----------
# Comment Styles
1. In this document the term source file refer to any (*.c and *.h) files.
2. It is important to comment every entity (function/variable/macro/) in a source file. 
3. The most common keyword in comment will be `@brief` . After the `@brief` keyword write the `What the function does` in a small sentence.  Then give one line gap and write the details  of the entity (function/variable/macro/). Sometimes it is better to write the equation or theorem or source/link of the algorithm the function is indented to implement in description.
4. In what follows, this document will give the commenting style in details.
5. If something new come up while coding please refer to [Doxygen documentation](https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html). 

Every source file {.c and .h}  will start with the following **COPYRIGHT** notice at the beginning of the file:

    /*
     * ELiPS is an Efficient Library for Pairing-based Systems
     * Copyright (C) 2008-2017 ELiPS Authors. Please refer to the COPYRIGHT file
     * for contact information.
     *
     * This file is part of ELiPS Project. ELiPS is legal property of its
     * developers, whose names are not listed here. 
     *
     * ELiPS is free software; you can redistribute it and/or
     * modify it under the terms of the GNU Lesser General Public
     * License as published by the Free Software Foundation; either
     * version 2.1 of the License, or (at your option) any later version.
     *
     * ELiPS is distributed in the hope that it will be useful,
     * but WITHOUT ANY WARRANTY; without even the implied warranty of
     * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
     * Lesser General Public License for more details.
     *
     * You should have received a copy of the GNU Lesser General Public License
     * along with ELiPS. If not, see <http://www.gnu.org/licenses/>.
     */

After the above copyright notice, the following style of comment should be added in source file.

    /** @file file_name.h
     *  @brief Brief description about the source file/header file.
     *
     *  Then here write about the small details what this source file is intended for.
     *  If it calculated prime field arithmetic then write what are the major funcion
     *  ality it provides though the public functions.  For example what type of 
     *  public funtions it will give or global variables you will need.
     *
     *  @author Full Name who write the code(email)
     *  @author 2nd author who made changes (fhacker) for 3rd made another @author tag
     *  @date The date code is created and modified
     *  @bug If there any known bugs it creates then write the dresciption
     */

If the file belongs to any module for example (`ELP_Fp2_BN.c`/`ELP_Fp2_BN.h`) is  BN curve towering we can create module (group) in comment using `@defgroup` command as follows 

    /**
     * @defgroup group_short_name Details Descriptive name in one line 
     */

Then we can add the source file in the group using `@ingroup` in comment as follows

    /**
     * @file file_name
     *
     * @brief Brief description about the source file/header file.
     *
     * @ingroup group_short_name
     */ 
## Macro 

Macros are declared in headers. Before writing comment on **Macros,** add this comment at first

    /*============================================================================*/
    /* Macro definitions                                                          */
    /*============================================================================*/

Comment each macros according to the following style. First part is describing the purpose. Next part is, if it take any input like function then short description about the parameter. 

    /**
     * Description about the purpose of this macro. If the it is a fuction type macro then
     * write details about what it will do. 
     *
     * @param[in] param_name         - pupose in short.
     */

**Macro example**

    /**
     * @brief Defines TRUE or FALSE using integer
     *
     * The TRUE_1 defines true as int 1 when boolean decesion in true.
     * FALSE_0 defines the oppsite
     */
    #define TRUE_1 1
    #define FALSE_0 0
    /**
     * @brief Collects a constant string to be used as identifier as version.
     *
     * @param[out] STRN            - the resulting parameter.
     * @param[in]  CONST           - the parameter is ginven as a string.
     * @param[in]  LEN             - the length of the string.
     */
    #define GET(STRN, CONST, LEN)      string_copy(STRN, CONST, LEN);


----------
## Functions

Commenting functions are almost same as commenting macros. Before started declaring function prototypes add the following line in the header file.

    /*============================================================================*/
    /* Function prototypes                                                        */
    /*============================================================================*/

 Comment according to the following examples for functions. 

    /**
     * Performs Elliptic Curve addition of two rational points over EFp2.
     *
     * @param[out] *ANS       - the result of ECA is retuned in ANS pointer.
     * @param[in]  *P1        - the pointer of 1st rational point input.
     * @param[in]  *P2        - the pointer of 2nd rational point input.
     */
    extern void EFp2_ECA(struct EFp2 *ANS, struct EFp2 *P1, struct EFp2 *P2)

For functions that do not take any parameter and return no value, comment as follows:

    /**
     * Generates the mother parameter as sigened binary form.
     */
    extern void generate_X();

For any functions that returns any value comment as follows using `@return` keyword

    /**
     * Check if the rationational point is point at infinity or not.
     * @param[in]  *P        - the pointer of rational point input.
     * @return Integer 1 if true otherwise false
     */
    extern int is_infinity(struct EFp *P);


----------
## Variables and Instances

Commenting styles for global variables, local variables, structures and enums are described in this section.
 
Before staring variables declaration in **extern** scope, the following comment in header file on top.

    /*============================================================================*/
    /* Variable declartions                                                       */
    /*============================================================================*/ 

**GLOBAL VARIABLES** 

    /**
     * @brief Use brief, otherwise the index won't have a brief explanation.
     *
     * Detailed explanation.
     */
    extern int is_params_set; 
    
    /**
     * @brief Global structure that contains the KSS16 curve public parameter.
     *
     * params is external structure of KSS16_params type which includes the prime
     * number, order r and Frobenius trace t.
     */
    extern struct KSS16_params params;

**STRUCTURE and ENUM**
Comment according to the example.

    /**
     * @brief Use brief, otherwise the index won't have a brief explanation.
     *
     * Detailed explanation.
     */
     enum BoxEnum_enum {
      BOXENUM_FIRST,  /**< Some documentation for first. */
      BOXENUM_SECOND, /**< Some documentation for second. */
      BOXENUM_ETC     /**< Etc. */
    };
    
    /**
     * @brief Use brief, otherwise the index won't have a brief explanation.
     *
     * Detailed explanation.
     */
     struct BoxStruct_struct {
      int a;    /**< Some documentation for the member BoxStruct#a. */
      int b;    /**< Some documentation for the member BoxStruct#b. */
      double c; /**< Etc. */
    }; 
----------
# Line break
- Keep one line break between two function implementation
    void EFp8_set(struct EFp8 *A, struct EFp8 *B){
        Fp8_set(&A->x, &B->x);
        Fp8_set(&A->y, &B->y);
        A->PoI = B->PoI;
    }
    // Line break
    void EFp8_set_poi(struct EFp8 *A){
        Fp8_set_ui(&A->x, 0);
        Fp8_set_ui(&A->y, 0);
        A->PoI = TRUE;
    }


- One Line break in header files are necessary to separate the function and comment.
- Comment in the implementation is optional but it is encouraged to comment where necessary. Follow `Comment Styles` for details.


# Version Control
## Development stage

Primary stage of development we will use `Git`. We will host our code in private repository in Bitbucket. To understand the basic work flow of `git`  use this [tutorial](https://www.atlassian.com/git/tutorials/learn-git-with-bitbucket-cloud)  from Bitbucket.
Or this one for more details https://www.codecademy.com/learn/learn-git.


## IMPORTANT NOTES 
  - Please do not use `git push` if there is any bugs\warnings in the code.
  - If `conflict` happens in the code and you do not understand which code to keep then discuss with the other member.
  - Make some details comment while you finally decide to `push`.
  - It’s better to `push` one functionality at a time that  multiple functionality\modules\files.
## Public release

 We will open the sources in github.com after completing the alpha version of the library.