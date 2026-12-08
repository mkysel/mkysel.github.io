---
title: "LeetCode 'Find All Possible Recipes from Given Supplies' Solution"
date: "2026-12-08"
categories: 
  - "coding-challenge"
  - "leetcode"
  - "golang"
excerpt: Given recipes, their ingredients and an infinite stock of supplies, return every recipe you can actually make.
---

##### Short Problem Definition:

You have information about `n` different recipes. You are given a string array `recipes` and a 2D string array `ingredients`. The `i`th recipe has the name `recipes[i]`, and you can create it if you have all the needed ingredients from `ingredients[i]`. A recipe can also be an ingredient for other recipes.

You are also given a string array `supplies` containing all the ingredients that you initially have, and you have an infinite supply of all of them.

Return a list of all the recipes that you can create. You may return the answer in any order.

#### Link

[Find All Possible Recipes from Given Supplies](https://leetcode.com/problems/find-all-possible-recipes-from-given-supplies/)

##### Complexity:

time complexity is `O(V + E)`

space complexity is `O(V + E)`

V is the number of distinct recipes, supplies and ingredients. E is the total length of all ingredient lists.

##### Execution:

This is [Course Schedule II](/leetcode-course-schedule-ii-solution/) with strings instead of integers. A recipe depends on its ingredients, and an ingredient is either a supply, another recipe, or something nobody has. The usual answer is Kahn's algorithm again. I stuck with the memoized DFS.

The three states from Course Schedule II are still here, but packed into two maps. `memo` is the done state, and it also stores the answer. `visiting` is the current DFS path. An item that is in neither map has not been seen yet. Supplies go straight into `memo` as `true`, so they are done before the search starts.

An item that is not a supply and not a recipe can never be made, so it returns `false`. Running into an item that is still `visiting` means a cycle, and that returns `false` too.

The part that needs a second look is memoizing `false` for everything on a cycle. In Course Schedule a cycle just aborts the whole answer. Here it only rules out the recipes caught in it, and that is correct because a recipe needs *all* of its ingredients. If recipe `B` hits recipe `A` while `A` is still `visiting`, then `B` needs `A` and `A` needs `B`. Neither can ever be made, so caching `false` for both is safe. With "any one ingredient is enough" semantics this would be wrong, and the answer would depend on the order of the DFS.

The output loop walks `recipes` in input order and keeps the ones `canMake` approves. Every item is resolved once, so the later calls are map lookups.

##### Solution:

```go
func findAllRecipes(recipes []string, ingredients [][]string, supplies []string) []string {
	needs := make(map[string][]string, len(recipes))
	for i, r := range recipes {
		needs[r] = ingredients[i]
	}

	memo := make(map[string]bool, len(supplies)) // done-state, with its answer
	for _, s := range supplies {
		memo[s] = true
	}
	visiting := make(map[string]bool)

	var canMake func(string) bool
	canMake = func(item string) bool {
		if ok, seen := memo[item]; seen {
			return ok
		}
		deps, isRecipe := needs[item]
		if !isRecipe || visiting[item] {
			return false // missing ingredient, or cycle
		}
		visiting[item] = true
		ok := true
		for _, d := range deps {
			if !canMake(d) {
				ok = false
				break
			}
		}
		delete(visiting, item)
		memo[item] = ok
		return ok
	}

	out := []string{}
	for _, r := range recipes {
		if canMake(r) {
			out = append(out, r)
		}
	}
	return out
}
```
