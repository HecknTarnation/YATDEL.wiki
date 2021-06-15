`if (!isRule2) {  `
          `  switch (dir) {  `
                case Left:  
                    return Direction.Down;  
                case Right:  
                    return Direction.Down;  
                case Up:  
                    return Direction.Left;  
                case Down:  
                    return Direction.Left;  
            }
        } else {  
            switch (dir) {  
                case Left:  
                    return Direction.Up;  
                case Right:  
                    return Direction.Up;  
                case Up:  
                    return Direction.Right;  
                case Down:  
                    return Direction.Right;  
            }  
        }`  