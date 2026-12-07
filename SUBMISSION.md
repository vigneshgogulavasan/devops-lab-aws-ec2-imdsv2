# Submission

Fork URL: https://github.com/vigneshgogulavasan/devops-lab-aws-ec2-imdsv2

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the command and the (redacted) output that fetched the role credentials from `169.254.169.254` with IMDSv1. Which three values did you get and what could you do with them from your laptop?

**Your answer:**

curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/clippy-imds-role-vignesh
{
  "Code" : "Success",
  "LastUpdated" : "2026-12-07T13:44:18Z",
  "Type" : "AWS-HMAC",
  "AccessKeyId" : "ASIA[REDACTED]",
  "SecretAccessKey" : "PRz[REDACTED]",
  "Token" : "IQoJb3JpZ2luX2VjEP7[REDACTED]",
  "Expiration" : "2026-12-07T20:19:53Z"
}

### Q2. Paste the `aws ec2 modify-instance-metadata-options` you used and the failed request afterwards. What is different about an IMDSv2 request, and why does a simple SSRF bug usually fail against it?

**Your answer:**

aws ec2 modify-instance-metadata-options --instance-id i-05634a545d1046985 --http-tokens required --http-put-response-hop-limit 1 --http-endpoint enabled
401

IMDSv2 introduces a two-step process:

Obtain a session token: Send an HTTP PUT request to the metadata token endpoint, specifying a token TTL.

Request metadata: Send an HTTP GET request with the returned token in the X-aws-ec2-metadata-token header.

SSRF vulnerabilities only allow GET requests or cannot control arbitrary headers. So, It usually fails against IMDSv2 because IMDSv2 requires a session token before allowing access to instance metadata.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

Your handle (from your IAM user name): vignesh
== The server ==
PASS  one running server tagged lab=aws-ec2-imdsv2 and student=vignesh
PASS  IMDSv2 is REQUIRED (HttpTokens = required)
PASS  the hop limit is 1 (a container or a proxy one hop away cannot reach the metadata service)
PASS  the metadata service is still enabled (the role must keep working)
PASS  a role is attached through an instance profile
PASS  the role has no AWS managed policy (the broad AmazonS3ReadOnlyAccess is gone)
PASS  any permission it still has is narrow: no '*' in actions or resources (an empty policy is fine)
PASS  SSH (22) is allowed from one /32 address only
PASS  only ports 22 and 80 are open
== The attack, from inside the server ==
PASS  IMDSv1 (a plain GET, the way an SSRF bug makes it) is refused with 401
PASS  IMDSv2 (PUT for a token, then GET with the token) still works: 200
PASS  Clippy still answers on port 80

ALL CHECKS PASSED (12/12)

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

Checking account 686699774218, region us-east-1, handle vignesh
PASS  no running or stopped server tagged lab=aws-ec2-imdsv2 and student=vignesh
PASS  no security group clippy-imds-vignesh
PASS  no key pair clippy-imds-vignesh
PASS  no role or instance profile clippy-imds-role-vignesh
PASS  no clippy-imds.pem file left

TEARDOWN VERIFIED (5/5) in account 686699774218
