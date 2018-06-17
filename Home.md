Welcome to the redis_springmvc_mybaitis wiki!<br/>
<br/>
相应修改mysql及redis数据库连接配置<br/>
数据库脚本<br/>
Date: 2017-07-02 19:20:45
*/

SET FOREIGN_KEY_CHECKS=0;

-- ----------------------------
-- Table structure for userinfo
-- ----------------------------
DROP TABLE IF EXISTS `userinfo`;
CREATE TABLE `userinfo` (
  `ID` int(11) NOT NULL AUTO_INCREMENT,
  `NAME` varchar(20) NOT NULL,
  `AGE` int(5) DEFAULT NULL,
  `SEX` int(1) DEFAULT NULL,
  `ADD` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`ID`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8;

-- ----------------------------
-- Records of userinfo
-- ----------------------------
INSERT INTO `userinfo` VALUES ('1', '张三', '10', '0', '北京');
INSERT INTO `userinfo` VALUES ('2', '李四', '20', '1', '上海');
INSERT INTO `userinfo` VALUES ('3', '赵五', '23', '1', '广州');
INSERT INTO `userinfo` VALUES ('4', '钱六', '50', '0', '台湾');