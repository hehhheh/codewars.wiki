def next_bigger(n):
    l=list(map(int,str(n)))
    f=True
    tv,tvi,tv2,tv2i=-1,-1,-1,-1
    for x in range(len(l)-1,0,-1):
        if l[x]>l[x-1]:
            f = False
            tv,tvi=l[x-1],x-1
            tv2,tv2i=9,x
            break
    if f:
        return -1

    for x in range(len(l)-1,tvi,-1):
        if tv<l[x] and tv2>l[x]:
            tv2i,tv2=x,l[x]
    
    l[tvi],l[tv2i]=l[tv2i],l[tvi]
    l[tvi+1:]=sorted(l[tvi+1:])
    
    return int(''.join([str(x) for x in l]))  