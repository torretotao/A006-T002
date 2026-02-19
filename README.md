# A006-T002
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int r = sc.nextInt();
        int c = sc.nextInt();
        sc.nextLine();

        char[][] grid = new char[r][c];
        int sr = 0, sc2 = 0;

        for (int i = 0; i < r; i++) {
            String line = sc.nextLine();
            for (int j = 0; j < c; j++) {
                grid[i][j] = line.charAt(j);
                if (grid[i][j] == 'S') {
                    sr = i;
                    sc2 = j;
                }
            }
        }

        boolean[][] visited = new boolean[r][c];
        Queue<int[]> q = new LinkedList<>();
        q.add(new int[]{sr, sc2});
        visited[sr][sc2] = true;

        int[] dr = {-1, 1, 0, 0};
        int[] dc = {0, 0, -1, 1};

        while (!q.isEmpty()) {
            int[] cur = q.poll();
            int x = cur[0];
            int y = cur[1];

            if (grid[x][y] == 'E') {
                System.out.println("YES");
                return;
            }

            for (int i = 0; i < 4; i++) {
                int nx = x + dr[i];
                int ny = y + dc[i];

                if (nx >= 0 && ny >= 0 && nx < r && ny < c) {
                    if (!visited[nx][ny] && grid[nx][ny] != '#') {
                        visited[nx][ny] = true;
                        q.add(new int[]{nx, ny});
                    }
                }
            }
        }
        System.out.println("NO");
    }
}
