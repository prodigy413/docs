```
resource "aws_vpc_security_group_ingress_rule" "rdp" {
  for_each = toset([
    "1.1.1.1/32",
    "2.2.2.2/32",
    "3.3.3.3/32"
  ])

  security_group_id = aws_security_group.test.id
  cidr_ipv4         = each.value
  ip_protocol       = "tcp"
  from_port         = 3389
  to_port           = 3389

  tags = {
    Name = "jobcenter-test-rdp-in"
  }
}
```
