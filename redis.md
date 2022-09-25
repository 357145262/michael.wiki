 1. Connection reset by peer
 lettuce:
    cluster:
        refresh:
          adaptive: true
          #20秒自动刷新一次
          period: 20
spring.redis.jedis.pool.test-while-idle=true
