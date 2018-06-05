Creation of local IAM user with a Tenable AWS Connector policy attached to it, and also an access key to use programmaticaly. The created user does not have AWS console access since it is created to act as a service account. Note: The output of the Cloudformation stack is the Access key ID and the secret access key, so please delete the CloudFormation stack once the access key is securely copied. Deleting the stack would not delete the resources since 'retain' property is set for all stack resources.

Below is the IAM permissions required to run this stack:

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "iam:ListServerCertificates",
                "iam:ListPoliciesGrantingServiceAccess",
                "iam:ListServiceSpecificCredentials",
                "iam:ListMFADevices",
                "iam:ListSigningCertificates",
                "iam:CreateUser",
                "iam:ListVirtualMFADevices",
                "iam:CreateAccessKey",
                "iam:ListInstanceProfilesForRole",
                "iam:ListSSHPublicKeys",
                "iam:ListAttachedRolePolicies",
                "iam:ListAttachedUserPolicies",
                "iam:ListAttachedGroupPolicies",
                "iam:ListRolePolicies",
                "iam:ListAccessKeys",
                "iam:ListPolicies",
                "iam:ListSAMLProviders",
                "iam:ListGroupPolicies",
                "iam:ListEntitiesForPolicy",
                "iam:ListRoles",
                "cloudformation:*",
                "iam:ListUserPolicies",
                "iam:ListInstanceProfiles",
                "iam:CreatePolicy",
                "iam:ListPolicyVersions",
                "iam:ListOpenIDConnectProviders",
                "iam:GetUserPolicy",
                "iam:ListGroupsForUser",
                "iam:PutUserPolicy",
                "iam:ListAccountAliases",
                "iam:ListUsers",
                "iam:ListGroups",
                "iam:GetUser",
                "iam:GetLoginProfile",
                "iam:GetAccountSummary"
            ],
            "Resource": "*"
        }
    ]
}