def longest_slide_down(pyramid):
    for x in range(len(pyramid)-2,-1,-1):
        t=[]
        for y in range(len(pyramid[x])):
            t.append(max([pyramid[x][y]+pyramid[x+1][y],pyramid[x][y]+pyramid[x+1][y+1]]))
        pyramid[x]=t
    return pyramid[0][0]