# Week-25
*30/11/26 - 06/12/26*

## AWS IAM

Users, Groups, and Roles are called IAM Identities. IAM Policies are separated from the other entities above because they are not an IAM Identity. Instead, they are attached to IAM Identities so that the IAM Identity in question can perform its necessary function.

Priority Levels:
1. Explicit Deny: Denies access to a particular resource and this ruling cannot be overruled.
2. Explicit Allow: Allows access to a particular resource so long as there is not an associated Explicit Deny.
3. Default Deny (or Implicit Deny): IAM identities start off with no resource access. Access instead must be granted.

The AWS SDKs consist of libraries and sample code for various programming languages and platforms (for example, Java, Ruby, .NET, iOS, and Android). The SDKs provide a convenient way to create programmatic access to IAM and AWS.
Alternatively, I can also use the IAM Query API to make direct calls to the IAM service. IAM supports GET and POST requests for all actions.
Requests must be signed using an access key ID and a secret access key






## DSA

### Sliding Window

#### Longest Substring Without Repeating Characters
Given a string, find the length of the longest substring without duplicate characters.

I can create a hash map that stores the most recent index of each character. On a duplicate, move the left pointer directly past the previous occurrence of that character. I can keep track of the largest window size seen till now that is valid.

#### Max Consecutive Ones
Given a binary array an integer k, return the maximum number of consecutive 1's in the array if you can flip at most k 0's.
Once a valid window of size W exists, only a larger window can improve the answer. So instead of shrinking when the zero count exceeds k, slide the window: advance left once for each over-budget right, so both pointers move forward together and the size holds.
