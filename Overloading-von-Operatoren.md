# Overloading von Operatoren
In V können die folgenden Operatoren überladen werden: +, -, * und /.

``` v
struct Vec {
    x int
    y int
}

fn (a Vec) str() string { 
    return '{$a.x, $a.y}' 
}

fn (a Vec) + (b Vec) Vec {
    return Vec {
        a.x + b.x , 
        a.y + b.y 
    }
}

fn (a Vec) - (b Vec) Vec {
    return Vec {
        a.x - b.x, 
        a.y - b.y
    }
}
fn (a Vec) * (b Vec) Vec {
    return Vec {
        a.x - b.x, 
        a.y - b.y
    }
}

fn (a Vec) / (b Vec) Vec {
    return Vec {
        a.x - b.x, 
        a.y - b.y
    }
}
``` 