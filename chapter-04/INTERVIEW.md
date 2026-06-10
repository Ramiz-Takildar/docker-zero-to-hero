# Chapter 4 Interview Questions

## Q1: What's the difference between EXPOSE and -p?

**Answer:**
- `EXPOSE`: Documents intent, no functional effect
- `-p`: Actually publishes port to host

## Q2: When should you use host networking?

**Answer:**
- High performance requirements
- Bypassing NAT
- Accessing host services directly

## Q3: How do containers communicate?

**Answer:**
1. Same network: Use container name as hostname
2. Different networks: Published ports
3. Host network: localhost

## Q4: What are the default networks?

**Answer:**
- bridge: Default isolated network
- host: Host network stack
- none: No networking
