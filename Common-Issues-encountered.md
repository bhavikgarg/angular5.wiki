**Error**

> `node_modules/rxjs/Subject.d.ts(16,22): error TS2415: Class 'Subject<T>' incorrectly extends base class 'Observable<T>'.`<br>
>   `Types of property 'lift' are incompatible.`<br>
>     `Type '<R>(operator: Operator<T, R>) => Observable<T>' is not assignable to type '<R>(operator: Operator<T, R>) => Observable<R>'.`<br>
>       `Type 'Observable<T>' is not assignable to type 'Observable<R>'.`<br>
>          `Type 'T' is not assignable to type 'R'.`<br>

**Workaround** 

1. Simple solution is to upgrade rxjs to 5.4.2 or above if possible (TS v2.4.1) 
`npm install --save rxjs@^5.4.2`

2. Alternate Solution : 
In `tsconfig.json`, set `noStrictGenericChecks` in "compilerOptions" to `true`
`{
    "compilerOptions": {
        "noStrictGenericChecks": true
    }
}`
On the command line it's `--noStrictGenericChecks`

### Reason for the error
TypeScript 2.4 has a strictness change, and Subject<T> isn't lifting to the correct Observable. The signature really should have been
`<R>(operator: Operator<T, R>) => Observable<R>`
