# Page overview
This page will give a more technical description of the model code. The naming conventions used throughout are the following (we tried to follow PEP-8 as best we could but there might be some inconsistences):

---

*Classes* are `CamelCased`

*Methods which are called outside themselves (i.e., are called in other class methods)*: `underscores_and_lowercased`

*Methods which are only used internally in a class*: `_as_above_but_with_an_underscore_at_the_beginning`

*Attributes*: `lowercase_and_underscore`

*Constants*: `ALL_CAPS`

---

The documentation throughout uses the following format:

`method or attribute we're describing` (data type, like "Numpy array" or "float"): description of thing with example implementation, call, or equation

---

Ok, with the administrative stuff out of the way, let's get into it!

# Model structure
The framework of TCREZClimate is built upon a path dependent binomial tree structure. By "binomial," we mean that from every node on the tree, two branches emanate leading to two future states within the tree. 

## `TreeModel`

# Climate and emissions

## `Climate`

## `EmissionsBaseline`

# Economics 

## `Cost`

## `Damage`

## `DamageSimulation`

## `EZUtility`

# Optimization

## `GeneticAlgorithm`

## `GradientDescent`

# Analysis scripts

## `OutputUnpacker`

## `TreeDiagram`