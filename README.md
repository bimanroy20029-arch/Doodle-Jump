#include <GLUT/glut.h>
#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

const int WIDTH = 500;
const int HEIGHT = 700;

float playerX = 250;
float playerY = 100;
float playerW = 40;
float playerH = 40;
float velocityY = 0;
float gravity = -0.35;
float jumpPower = 12;

int score = 0;
bool gameOver = false;

struct Platform {
    float x, y, w, h;
};

Platform platforms[8];

void drawText(float x, float y, string text) {
    glRasterPos2f(x, y);
    for (char c : text) {
        glutBitmapCharacter(GLUT_BITMAP_HELVETICA_18, c);
    }
}

void drawRect(float x, float y, float w, float h) {
    glBegin(GL_QUADS);
    glVertex2f(x, y);
    glVertex2f(x + w, y);
    glVertex2f(x + w, y + h);
    glVertex2f(x, y + h);
    glEnd();
}

void resetGame() {
    playerX = 250;
    playerY = 100;
    velocityY = 0;
    score = 0;
    gameOver = false;

    for (int i = 0; i < 8; i++) {
        platforms[i].w = 90;
        platforms[i].h = 15;
        platforms[i].x = rand() % (WIDTH - 100);
        platforms[i].y = i * 90;
    }
}

void display() {
    glClear(GL_COLOR_BUFFER_BIT);

    glColor3f(0.55, 0.80, 1.0);
    drawRect(0, 0, WIDTH, HEIGHT);

    glColor3f(1.0, 1.0, 1.0);
    drawText(20, HEIGHT - 30, "Score: " + to_string(score));

    glColor3f(0.1, 0.7, 0.2);
    for (int i = 0; i < 8; i++) {
        drawRect(platforms[i].x, platforms[i].y, platforms[i].w, platforms[i].h);
    }

    glColor3f(1.0, 0.2, 0.2);
    drawRect(playerX, playerY, playerW, playerH);

    glColor3f(0, 0, 0);
    drawText(playerX + 12, playerY + 12, ":)");

    if (gameOver) {
        glColor3f(0, 0, 0);
        drawText(190, 380, "GAME OVER");
        drawText(140, 340, "Press R to Restart");
    }

    glutSwapBuffers();
}

void update(int value) {
    if (!gameOver) {
        velocityY += gravity;
        playerY += velocityY;

        for (int i = 0; i < 8; i++) {
            if (velocityY < 0 &&
                playerX + playerW > platforms[i].x &&
                playerX < platforms[i].x + platforms[i].w &&
                playerY > platforms[i].y &&
                playerY < platforms[i].y + platforms[i].h + 10) {
                velocityY = jumpPower;
            }
        }

        if (playerY > HEIGHT / 2) {
            float moveDown = playerY - HEIGHT / 2;
            playerY = HEIGHT / 2;
            score += moveDown;

            for (int i = 0; i < 8; i++) {
                platforms[i].y -= moveDown;

                if (platforms[i].y < 0) {
                    platforms[i].y = HEIGHT;
                    platforms[i].x = rand() % (WIDTH - 100);
                }
            }
        }

        if (playerX < 0) playerX = WIDTH;
        if (playerX > WIDTH) playerX = 0;

        if (playerY < -50) {
            gameOver = true;
        }
    }

    glutPostRedisplay();
    glutTimerFunc(16, update, 0);
}

void keyboard(unsigned char key, int x, int y) {
    if (key == 'r' || key == 'R') {
        resetGame();
    }
}

void specialKeys(int key, int x, int y) {
    if (!gameOver) {
        if (key == GLUT_KEY_LEFT) {
            playerX -= 25;
        }
        if (key == GLUT_KEY_RIGHT) {
            playerX += 25;
        }
    }
}

void setup() {
    glClearColor(0.55, 0.80, 1.0, 1);
    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    gluOrtho2D(0, WIDTH, 0, HEIGHT);
}

int main(int argc, char** argv) {
    srand(time(0));

    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB);
    glutInitWindowSize(WIDTH, HEIGHT);
    glutCreateWindow("Sky Jumper - C++ GLUT Game");

    setup();
    resetGame();

    glutDisplayFunc(display);
    glutSpecialFunc(specialKeys);
    glutKeyboardFunc(keyboard);
    glutTimerFunc(16, update, 0);

    glutMainLoop();
    return 0;
}