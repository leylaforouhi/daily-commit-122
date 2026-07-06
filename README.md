
def decimal_to_binary(number):
    return bin(number)[2:]

if __name__ == "__main__":
    value = 42
    print(f"Decimal: {value}")
    print(f"Binary: {decimal_to_binary(value)}")
