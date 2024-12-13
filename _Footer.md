Detailed Breakdown of the 2D Raycasting Engine in C++
=====================================================

In this detailed breakdown, we'll examine the key components of the 2D raycasting engine, going step-by-step through the code to understand how each part functions. This will help you get a clear understanding of how the raycasting process works and how to manipulate the code for different behaviors.

* * * * *

### 1\. **Defining the Vector Structure (`vec2`)**

We begin by defining a structure to store 2D coordinates (x, y). This is important because we will use vectors to represent both the player's position and the direction of the rays.

cpp

Copy code

`struct vec2 {
    float x;
    float y;
};`

#### Explanation:

-   **`vec2`**: This structure holds two floating-point numbers, `x` and `y`, that represent a 2D vector or position.
-   We'll use this structure to store the player's position (`p_pos`) and the ray's direction (`r_dir`).

* * * * *

### 2\. **Map Representation (`map`)**

Next, we define the environment (or map) where the player will navigate. This is a simple 8x8 grid, where `1` represents a wall and `0` represents an empty space.

cpp

Copy code

`int map[8][8] = {
    {1, 1, 1, 1, 1, 1, 1, 1},
    {1, 0, 0, 0, 0, 0, 0, 1},
    {1, 1, 1, 1, 0, 0, 0, 1},
    {1, 0, 0, 1, 0, 0, 0, 1},
    {1, 0, 0, 1, 0, 0, 0, 1},
    {1, 0, 0, 0, 0, 1, 1, 1},
    {1, 0, 0, 0, 0, 0, 0, 1},
    {1, 1, 1, 1, 1, 1, 1, 1},
};`

#### Explanation:

-   The `map` is a static 2D grid representing walls and empty spaces.
-   The walls (1s) block the rays, while the empty spaces (0s) allow rays to pass through.
-   This grid is small (8x8), but you can scale it up for larger environments.

* * * * *

### 3\. **Field of View and Raycasting Parameters**

In this section, we set up parameters for the player's field of view (FOV) and raycasting resolution.

cpp

Copy code

`int FOV = 60;                          // Field of View (degrees)
const int t_width = 80;                 // Screen width in characters
const int t_height = 24;                // Screen height in characters
float ray_angle_step = to_radians((float)FOV) / t_width;  // Angle step between rays
float p_angle = 90.0f;                  // Initial angle of the player
float p_angle_rad = to_radians(p_angle); // Angle in radians
vec2 p_pos = { 4.0f, 4.0f };           // Initial player position`

#### Explanation:

-   **FOV**: The player's field of view, which is 60 degrees in this example. The more rays you cast, the wider your field of view.
-   **`t_width` and `t_height`**: These values determine the resolution of the screen. The screen will be rendered as an 80x24 grid, where each character represents a part of the environment.
-   **`ray_angle_step`**: This calculates the angle between each ray. It's based on the FOV and the screen width (`t_width`).
-   **`p_angle`**: The player's initial viewing angle, which starts at 90 degrees (facing "up").
-   **`p_pos`**: The player's initial position in the map, set to coordinates (4, 4) in this example.

* * * * *

### 4\. **The `to_radians()` Function**

The `to_radians()` function is a utility function that converts degrees to radians. This is necessary because trigonometric functions in C++ (such as `sin` and `cos`) expect the angle to be in radians.

cpp

Copy code

`float to_radians(float degrees) {
    return degrees * (M_PI / 180.0f);
}`

#### Explanation:

-   **Conversion**: The formula for converting degrees to radians is `radians = degrees * (π / 180)`.
-   **M_PI**: This is a constant for the value of π (approximately 3.14159265358979323846).

* * * * *

### 5\. **Casting Rays (`cast_thee()` Function)**

The `cast_thee()` function is where the raycasting happens. It calculates the direction of each ray and checks for collisions with the environment.

cpp

Copy code

`void cast_thee(char* screen) {
    for (int i = 0; i < t_width; i++) {
        float r_angle = p_angle_rad - to_radians((float)FOV / 2) + (i * ray_angle_step);
        vec2 r_dir = { cos(r_angle), sin(r_angle) };`

#### Explanation:

-   **Loop through screen width**: We loop through each column of the screen (`i` ranges from 0 to `t_width`).
-   **Calculate the ray direction (`r_angle`)**:
    -   The starting angle for the first ray is the player's angle (`p_angle_rad`) minus half the FOV.
    -   Then, we add an increment for each column (`i * ray_angle_step`) to simulate a field of view.
-   **`r_dir`**: The ray's direction is calculated using trigonometric functions `cos` and `sin`. These functions give the unit vector for the direction of the ray.

* * * * *

#### 6\. **Raycasting Loop and Collision Detection**

We now enter a loop where we cast each ray step by step, checking for collisions with walls.

cpp

Copy code

 `float dis = 0.0f;    // Distance the ray has traveled
        bool hit = false;    // Flag to determine if the ray hits a wall

        while (!hit && dis < 20.0f) {  // Limit ray distance
            dis += 0.1f;  // Move the ray forward by 0.1 units per step
            int map_x = (int)(p_pos.x + r_dir.x * dis);
            int map_y = (int)(p_pos.y + r_dir.y * dis);

            if (map_x < 0 || map_x >= 8 || map_y < 0 || map_y >= 8 || map[map_y][map_x] == 1) {
                hit = true;  // Ray hits a wall or goes out of bounds
            }
        }`

#### Explanation:

-   **`dis`**: Tracks how far the ray has traveled.
-   **Collision detection**:
    -   We increment the distance by `0.1f` per step.
    -   We calculate the map coordinates (`map_x`, `map_y`) based on the player's position (`p_pos.x`, `p_pos.y`) and the ray's direction (`r_dir`).
    -   The ray stops when it hits a wall (where `map[map_y][map_x] == 1`) or goes out of bounds of the map.

* * * * *

#### 7\. **Wall Height Calculation and Screen Rendering**

After detecting a collision, we calculate the height of the wall based on how far the ray traveled and update the screen.

cpp

Copy code

 `int w_height = (int)(t_height / dis); // Wall height based on distance

        for (int y = 0; y < t_height; y++) {
            if (y < t_height / 2 - w_height / 2 || y > t_height / 2 + w_height / 2)
                screen[y * t_width + i] = ' ';  // Empty space
            else
                screen[y * t_width + i] = '#';  // Wall
        }
    }
}`

#### Explanation:

-   **`w_height`**: The wall height is inversely proportional to the distance (`dis`) the ray has traveled. The closer the wall, the taller it appears on the screen.
-   **Screen update**:
    -   We loop through the screen's height (`y` from 0 to `t_height`).
    -   For pixels outside the wall height range, we place empty spaces (`' '`).
    -   For pixels within the wall height range, we place a `#` to represent the wall.

* * * * *

### 8\. **Rendering the Screen (`render()` Function)**

The `render()` function is responsible for updating the console screen with the new view after every frame.

cpp

Copy code

`void render(char* screen) {
    HANDLE hConsole = GetStdHandle(STD_OUTPUT_HANDLE);
    COORD coord;

    for (int y = 0; y < t_height; y++) {
        for (int x = 0; x < t_width; x++) {
            coord.X = x;
            coord.Y = y;
            SetConsoleCursorPosition(hConsole, coord);
            std::cout << screen[y * t_width + x];
        }
    }
}`

#### Explanation:

-   **Console Positioning**: We use `SetConsoleCursorPosition()` to move the cursor to the correct position on the console.
-   **Rendering the Screen**: For each screen coordinate (`x`, `y`), the character from the `screen` array is printed to the console.

* * * * *

### 9\. **Handling Player Input (`main()` Function)**

In the `main()` function, we handle player input for movement and rotation.

cpp

Copy code

`while (true) {
    cast_thee(screen);  // Cast the rays and update the screen
    render(screen);     // Render the updated screen

    if (GetAsyncKeyState(VK_LEFT)) {
        p_angle -= 1.0f;  // Rotate left
        p_angle_rad = to_radians(p_angle);
    }
    if (GetAsyncKeyState(VK_RIGHT)) {
        p_angle += 1.0f;  // Rotate right
        p_angle_rad = to_radians(p_angle);
    }
}`

#### Explanation:

-   **Player Rotation**: The player can rotate left or right by pressing the left or right arrow keys. The angle is updated, and we convert it to radians using `to_radians()`.
-   **Main Loop**: The raycasting process (`cast_thee()`) and screen rendering (`render()`) are continuously called in the loop to update the display as the player moves.

* * * * *

### Conclusion

This step-by-step breakdown explains how the 2D raycasting engine works. By starting with the player's position, casting rays in a loop, checking for collisions, and rendering the result, we've built the core of a simple raycasting engine. You can enhance this engine by adding more complex features like textures, 3D projections, or more detailed environments!