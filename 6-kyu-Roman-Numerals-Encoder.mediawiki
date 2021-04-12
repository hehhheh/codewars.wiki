def solution(n):
    s1=[1000,500,100,50,10,5,1]
    s2=[]
    s3=["M","D","C","L","X","V","I"]
    for i in range(len(s1)):
        s2.append(n//s1[i])
        n=n%s1[i]
    for i in range(len(s2)):
        s2[i]=(s2[i],s3[i])
    s4="".join([x*y if y!=-1 else y for (x,y) in s2])
    s4 = s4.replace("DCCCC","CM").replace("CCCC", "CD")
    s4 = s4.replace("LXXXX","XC").replace("XXXX", "XL")
    s4 = s4.replace("VIIII","IX").replace("IIII", "IV")
    return s4