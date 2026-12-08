---
title: "LeetCode 'Course Schedule II' Solution"
date: "2026-12-08"
categories: 
  - "coding-challenge"
  - "leetcode"
  - "golang"
  - "python"
excerpt: Return an order in which you can take all courses given their prerequisites, or an empty array if there is none.
---

##### Short Problem Definition:

There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a, b]` indicates that you must take course `b` first if you want to take course `a`.

Return the ordering of courses you should take to finish all courses. If there are many valid answers, return any of them. If it is impossible to finish all courses, return an empty array.

#### Link

[Course Schedule II](https://leetcode.com/problems/course-schedule-ii/)

##### Complexity:

time complexity is `O(V + E)`

space complexity is `O(V + E)`

##### Execution:

This is a topological sort. The standard answer is Kahn's algorithm with in-degree counts and a queue. I went with DFS instead, because the cycle check falls out of it for free.

The trick is which way the edges point. I store `deps[a] = [b, ...]`, so every edge goes from a course to its prerequisite. A post-order DFS emits a node only after all of its dependencies are emitted. That is already a valid course order. No reversing at the end, which is the step people usually forget when they draw the edges the other way.

Every node has three states:

- unvisited - not seen yet
- visiting - on the current DFS path
- done - emitted, together with everything it depends on

Running into a `visiting` node means a back edge, so there is a cycle and the answer is `[]`. Running into a `done` node is fine. It is the diamond case, where two courses share a prerequisite, and we skip it. With only two states you cannot tell those apart. You either report false cycles or emit duplicates.

The Go version is recursive. Goroutine stacks grow on demand, so 2000 courses in one long chain is not a problem. Python's default recursion limit is 1000, and a chain of 2000 courses blows right through it. So the Python version runs the same DFS on an explicit stack. Each frame holds the node and the index of the next dependency to look at.

Recursive code is easier to write and easier to read. I generally avoid it in Python, and try to go for tail recursion in any other language.

##### Solution:

```go
func findOrder(numCourses int, prerequisites [][]int) []int {
	// deps[a] = courses that must come before a
	deps := make([][]int, numCourses)
	for _, p := range prerequisites {
		a, b := p[0], p[1]
		deps[a] = append(deps[a], b)
	}

	const (
		unvisited = iota
		visiting
		done
	)
	state := make([]int, numCourses)
	order := make([]int, 0, numCourses)

	var visit func(int) bool // returns false on cycle
	visit = func(c int) bool {
		switch state[c] {
		case visiting:
			return false // back edge → cycle
		case done:
			return true // already emitted (diamond case)
		}
		state[c] = visiting
		for _, d := range deps[c] {
			if !visit(d) {
				return false
			}
		}
		state[c] = done
		order = append(order, c) // post-order: all deps already emitted
		return true
	}

	for c := 0; c < numCourses; c++ {
		if !visit(c) {
			return []int{}
		}
	}
	return order
}
```

* * *

```python
from typing import List

class Solution:
    def findOrder(self, numCourses: int, prerequisites: List[List[int]]) -> List[int]:
        deps = [[] for _ in range(numCourses)]       # deps[a] = must come before a
        for a, b in prerequisites:
            deps[a].append(b)

        UNVISITED, VISITING, DONE = 0, 1, 2
        state = [UNVISITED] * numCourses
        order = []

        for root in range(numCourses):
            if state[root] != UNVISITED:
                continue
            stack = [(root, 0)]                      # (node, index of next dep to visit)
            state[root] = VISITING
            while stack:
                node, i = stack[-1]
                if i < len(deps[node]):
                    stack[-1] = (node, i + 1)
                    d = deps[node][i]
                    if state[d] == VISITING:
                        return []                    # back edge → cycle
                    if state[d] == UNVISITED:
                        state[d] = VISITING
                        stack.append((d, 0))
                else:                                # all deps done → post-order emit
                    stack.pop()
                    state[node] = DONE
                    order.append(node)
        return order
```
