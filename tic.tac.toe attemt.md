# main

import pygame
pygame.init()

screen = pygame.display.set_mode((600, 600))

running = True


while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

  

    pygame.draw.line(screen, (0, 0, 255),  (200, 0), (200, 600), 5)
    pygame.draw.line(screen, (0, 0, 255),  (400, 0), (400, 600), 5)


    

    pygame.draw.line(screen, (0, 0, 255),  (0, 200), (600, 200), 5)
    pygame.draw.line(screen, (0, 0, 255),  (0, 400), (600, 400), 5)

    pygame.display.flip()



    





























