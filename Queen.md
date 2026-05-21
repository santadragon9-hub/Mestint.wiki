from search import Problem, Trial_Error


def tuple_to_list(m):
    return [list(x) for x in m]

def list_to_tuple(m):
    return tuple(tuple(x) for x in m)


class QueenProblem(Problem):
    def __init__(self, n):
        # Fill out the __init__ call with only the initial state of the problem (in tuple of tuples format)
        self.n = n

        # initial_state = (
        #     (0, 0, 0, 0),
        #     (0, 0, 0, 0),
        #     (0, 0, 0, 0),
        #     (0, 0, 0, 0)
        # )

        # li = tuple(0 for i in range(4)) # -> (0, 0, 0, 0)

        initial_state = []
        for i in range(self.n):
            row = []
            for j in range(self.n):
                row.append(0)
            initial_state.append(tuple(row))
        initial_state = tuple(initial_state)

        super().__init__(initial_state)


    def actions(self, state):
        # Return a list of possible actions in "o i j" format where
        # i is the row (from 1 to 4) and j is the column (from 1 to 4)
        acts = []
        for i in range(1, self.n + 1):
            for j in range(1, self.n + 1):
                if state[i - 1][j - 1] == 0:
                    acts.append(f'o {i} {j}')
        return acts


    def result(self, state, action):
        # Return with the new state of the result of the action parameter used in the state parameter.
        # Tip: don't forget to convert state to list of lists and then convert the result back to tuple of tuples
        i, j = action.split(' ')[1:]
        i, j = int(i), int(j)

        new_state = tuple_to_list(state)

        for k in range(1, self.n + 1):
            for l in range(1, self.n + 1):
                if i == k and j == l:
                    new_state[k - 1][l - 1] = 1
                elif i == k or j == l or abs(i - k) == abs(j - l):
                    new_state[k - 1][l - 1] = 2

        return list_to_tuple(new_state)


    def goal_test(self, state):
        # For a given state parameter check if it is a goal state.
        # Tip 1: don't forget conversions; Tip 2: you can use any() or all() for easier implementation
        queen_cnt = 0
        for i in range(self.n):
            for j in range(self.n):
                if state[i][j] == 1:
                    queen_cnt += 1
        return queen_cnt == self.n


def print_matrix(m):
    for row in m:
        print(row)

def main():
    # Test every method that you created: actions, result, goal_test.
    # Also try to solve the problem using the Trial_Error method (found in the search library)
    my_queen_problem = QueenProblem(8)

    print(len(my_queen_problem.actions(my_queen_problem.initial)))

    print_matrix(my_queen_problem.result(my_queen_problem.initial, 'o 2 2'))



main()
