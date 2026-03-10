# BFS-p7
Practice program
# Graph using adjacency list
graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}
def bfs(graph, start):
    visited = set()
    queue = deque([start])
    visited.add(start)
    while queue:
        vertex = queue.popleft()
        print(vertex, end=" ")
        for neighbor in graph[vertex]:
            if neighbor not in visited:            visited.add(neighbor)
 queue.append(neighbor)
print("BFS Traversal:")
bfs(graph, 'A')

Output:
Output:

BFS Traversal:
A B C D E F
