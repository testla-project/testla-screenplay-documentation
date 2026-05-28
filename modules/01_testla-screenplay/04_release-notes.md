# Release Notes

## 1.2.2

This is a stabilization release. We removed methods on some elements which have only been ment for internal flow usage and were not supposed to be used in custom code.

#### 💫 Changes

The following methods have been remove:

##### Action

* getCanSkipOnFail
* getCallStack

##### Task

* getCanSkipOnFail
* getCallStack

##### Question

* getIsFailAsFalse
* getCallStack

## 1.2.1

Ensuring compatibility with node 24 and above.

#### 🐞 Fixes

##### Node 24+ compatibility

Previous version was incompatible with node 24 throwing an exception during execution time.
Full node 24 support now enabled.