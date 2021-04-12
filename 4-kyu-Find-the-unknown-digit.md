def solve_runes(runes):
    l=[]
    t1=runes.split("=")
    if t1[0].find("+")>=0:
        t2=t1[0].split("+")
        n1,op,n2=t2[0],"+",t2[1]
    elif t1[0].find("*")>=0:
        t2=t1[0].split("*")
        n1,op,n2=t2[0],"*",t2[1]
    elif t1[0].find("--")>=0:
        t2=t1[0].split("--")
        n1,op,n2=t2[0],"+",t2[1]
    elif t1[0].find("-")>=0:
        i=t1[0].find("-")
        if t1[0].find("-",i,len(t1[0]))>=0:
            t2=t1[0].rsplit("-",1)
            n1,op,n2=t2[0].replace("-",""),"-",t2[1]
            if t2[0][0]=="-":
                n1="-" + n1
        else:
            t2=t1[0].split("-")
            n1,op,n2=t2[0],"-",t2[1]  
    l.append(n1)
    l.append(op)
    l.append(n2)
    l.append(t1[1])
    print(runes)
    print(l)
    for i in range(10):
        l2=[]
        f=False
        for x in l:
            if x.find(str(i))>=0:
                f=True
                break
            if x.find("?")>=0:
                l2.append(x.replace("?",str(i)))
            else:
                l2.append(x)
        for x in l2:
            if x=="-" or x=="+" or x=="*":
                continue
            if x[0]=="-" and x[1]=="0":
                f=True
                break
            elif len(x)>=2 and x[0]=="0":
                f=True
                break
        if f:
            continue
            
        if l2[1]=="+":
            if int(l2[0])+int(l2[2])==int(l2[3]):
                return i
        elif l2[1]=="-":
            if int(l2[0])-int(l2[2])==int(l2[3]):
                return i
        elif l2[1]=="*":
            if int(l2[0])*int(l2[2])==int(l2[3]):
                return i
    return -1
    pass