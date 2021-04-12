def count_salutes(hallway):
    return 2*sum([hallway[i+1:].count("<") for i, x in enumerate(hallway) if x==">"])